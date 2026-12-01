# Episode prep template / Шаблон подготовки выпуска

Use `npm run episode -- prepare --slug <slug> --topic <map-id> --number <n>` to create `production/episodes/<slug>/prep.json`. Read the [full workflow](../../docs/episode-workflow.md).

1. Keep `slug` stable and `topic` connected to the same map node throughout preparation and release.
2. Write `title`, `description`, `intro` and discussion `questions` in both `en` and `ru`. Questions must correspond in the same order.
3. Add optional `sections: [{ "title": "…", "paragraphs": ["…"] }]` inside each language for longer background. Keep section counts aligned.
4. Add public references under `sources: [{ "label": { "en": "…", "ru": "…" }, "url": { "en": "https://…", "ru": "https://…" } }]`. Internal URLs must include their locale (`/…/` or `/ru/…/`). The legacy `source` path is only for existing polomodov.tech material.
5. For a scheduled YouTube broadcast, set the optional top-level `youtubeLiveUrl` to the HTTPS link for that specific stream. The homepage and brief show the link until the episode is published.
6. To show artwork for an upcoming episode, set the optional top-level `covers` field to `{ "en": "/covers/<slug>-en.webp", "ru": "/covers/<slug>-ru.webp" }`. Put both image files in `public/covers/`. PNG, JPEG and WebP are supported.
7. Review names, claims and sources, then run `npm run episode -- publish-prep --slug <slug>`. This updates the public brief. The recording and summary go through the episode release workflow after review.

В публичный файл идут проверенные формулировки и источники. Исследования и сценарий остаются в рабочем пакете; расшифровки, записи и личные контакты — в игнорируемой `.private/`.
