<script setup lang="ts">
import { reviewUrl, type Submission } from '@playground/shared'

const playgroundOrigin = String(useRuntimeConfig().public.playgroundOrigin || '')

const { data: tests } = await useTests()
const { selectedId, selected } = useSelectedTest(tests)

// Undefined rather than '' when there is no test yet - '' is not a valid identifier and
// the API rejects it, which would show an error where "nothing here yet" is the truth.
const { data: submissions, refresh, status } = await useFetch<Submission[]>('/api/submissions', {
  query: { testId: computed(() => selectedId.value || undefined) },
})

const selectedSubmission = ref<Submission | null>(null)

// A submission from another test must not stay open in the review pane after switching.
watch(selectedId, () => { selectedSubmission.value = null })

interface StudentGroup {
  examKey: string
  studentName: string
  submissions: Submission[]
}

const groups = computed<StudentGroup[]>(() => {
  const byKey = new Map<string, StudentGroup>()

  for (const submission of submissions.value ?? []) {
    const group = byKey.get(submission.examKey)
    if (group) {
      group.submissions.push(submission)
    } else {
      byKey.set(submission.examKey, {
        examKey: submission.examKey,
        studentName: submission.studentName,
        submissions: [submission],
      })
    }
  }

  return [...byKey.values()]
})

function openAt(submission: Submission): string {
  return reviewUrl(playgroundOrigin, submission)
}

function submittedLabel(submission: Submission): string {
  if (!submission.submittedAt) return 'unknown (imported)'
  return new Date(submission.submittedAt).toLocaleString('nl-BE')
}

function countLabel(count: number): string {
  return count === 1 ? '1 submission' : `${count} submissions`
}

/** Quote only where it matters, and double an embedded quote, as RFC 4180 has it. */
function csvCell(value: string): string {
  return /["\n\r,]/.test(value) ? `"${value.replaceAll('"', '""')}"` : value
}

const copyLabel = ref('copy as CSV')
const copyError = ref('')

async function copyAsCsv() {
  const rows = [
    ['student', 'key', 'submittedAt', 'url'],
    ...(submissions.value ?? []).map(s => [s.studentName, s.examKey, s.submittedAt ?? '', s.url]),
  ]

  copyError.value = ''
  try {
    await navigator.clipboard.writeText(rows.map(row => row.map(csvCell).join(',')).join('\n'))
    copyLabel.value = `copied ${countLabel(rows.length - 1)}`
    setTimeout(() => { copyLabel.value = 'copy as CSV' }, 2000)
  } catch {
    copyError.value = 'The browser refused clipboard access; give the page focus and try again.'
  }
}
</script>

<template>
  <div>
    <TestPicker v-model="selectedId" :tests="tests" label="Showing submissions for" />

    <div class="split">
      <section class="panel">
        <div class="row" style="justify-content: space-between; align-items: center; margin-bottom: 12px">
          <h2 style="margin: 0">Submissions</h2>
          <div class="row">
            <button class="btn" type="button" :disabled="!submissions?.length" @click="copyAsCsv">
              {{ copyLabel }}
            </button>
            <button class="btn" type="button" :disabled="status === 'pending'" @click="refresh()">Refresh</button>
          </div>
        </div>

        <p v-if="copyError" class="error" role="alert">{{ copyError }}</p>

        <p v-if="!tests?.length" class="muted">
          No tests yet. Create one on the Exam keys page, then issue keys for it.
        </p>

        <p v-else-if="!submissions?.length" class="muted">
          Nothing submitted for {{ selected?.label }} yet. Students post here from the
          playground with their exam key.
        </p>

        <template v-else>
          <p class="muted" style="margin: 0 0 8px">
            {{ countLabel(submissions.length) }} from {{ groups.length }}
            {{ groups.length === 1 ? 'student' : 'students' }} in {{ selected?.label }}, newest first
          </p>

          <div class="scroll-y">
            <ul class="reset stack">
              <li v-for="group in groups" :key="group.examKey">
                <details class="group">
                  <summary>
                    <span>{{ group.studentName }}</span>
                    <code class="muted">{{ group.examKey }}</code>
                    <span class="muted count">{{ countLabel(group.submissions.length) }}</span>
                  </summary>

                  <ul class="reset">
                    <li v-for="submission in group.submissions" :key="submission.id">
                      <button
                        class="pick"
                        type="button"
                        :aria-current="selectedSubmission?.id === submission.id ? 'true' : undefined"
                        @click="selectedSubmission = submission"
                      >
                        {{ submittedLabel(submission) }}
                      </button>
                    </li>
                  </ul>
                </details>
              </li>
            </ul>
          </div>
        </template>
      </section>

      <section class="panel">
        <div v-if="!selectedSubmission" class="muted">
          <h2>Review</h2>
          <p>Pick a submission to open it here.</p>
        </div>

        <div v-else class="stack">
          <div class="row" style="justify-content: space-between; align-items: center">
            <h2 style="margin: 0">{{ selectedSubmission.studentName }}</h2>
            <a class="btn" :href="openAt(selectedSubmission)" target="_blank" rel="noopener noreferrer">
              Open in a tab
            </a>
          </div>

          <!--
            Safe to embed because this frame is CROSS-ORIGIN: the playground runs on its own
            host, so student code cannot read this document, its cookies or its storage.
            allow-same-origin refers to the framed document's own origin, not ours.
            Crucially allow-top-navigation is absent, so nothing in there can retarget this
            admin tab at a page that looks like the login screen.
          -->
          <iframe
            :key="selectedSubmission.id"
            :src="openAt(selectedSubmission)"
            class="review-frame"
            sandbox="allow-scripts allow-same-origin allow-forms allow-modals"
            :title="`Submission by ${selectedSubmission.studentName}`"
          />

          <p class="muted mono" style="word-break: break-all">
            Submitted link: {{ selectedSubmission.url }}
          </p>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.group {
  border: 1px solid var(--line);
  border-radius: 5px;
  background: var(--panel-2);
}

.group summary {
  display: flex;
  align-items: baseline;
  gap: 10px;
  padding: 8px 10px;
  cursor: pointer;
}

.group summary:hover {
  color: var(--accent);
}

.count {
  margin-left: auto;
  font-size: 12px;
}

.pick {
  font: inherit;
  font-family: var(--mono);
  font-size: 13px;
  width: 100%;
  text-align: left;
  padding: 6px 10px 6px 26px;
  border: 0;
  border-top: 1px solid var(--line);
  background: none;
  color: var(--fg-dim);
  cursor: pointer;
}

.pick:hover {
  background: var(--panel);
  color: var(--fg);
}

.pick[aria-current] {
  color: var(--fg);
  box-shadow: inset 3px 0 0 var(--accent);
}
</style>
