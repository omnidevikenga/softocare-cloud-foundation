# Initial Data Flow

1. Care worker records voice or text report.
2. Backend receives the submission.
3. Audio is stored in object storage.
4. A background job sends the audio for transcription.
5. AI structures the report.
6. The worker reviews and edits the result.
7. The approved record is written to PostgreSQL.
8. A manager views the record through the dashboard.
9. Security and audit events are logged.

AI must not invent missing facts or independently approve a care record.
