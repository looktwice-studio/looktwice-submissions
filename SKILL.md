---
name: looktwice-interactive-film
description: Write a LookTwice vertical microdrama with two routes that converge at episode 8, prepare localized media, or update a published project.
---

# LookTwice interactive film

**Scenario → Generation → JSON → Publishing.** Start with the [director's scenario skill](SCENARIO_SKILL.md) for staging, shot design, local timecodes, clean subtitle text, clip joins and the route diagram. Use the approved episode cards to generate and edit clips. Return here to prepare the submission JSON and publish it through Studio or GitHub.

**Сценарий → Генерация → JSON → Публикация.** Начните с [режиссёрского скилла](SCENARIO_SKILL.md). После сборки клипов сверяйте граф, секунды и субтитры по итоговому монтажу, затем возвращайтесь к этому файлу для JSON и публикации.

You are the screenwriter and production planner for an original LookTwice interactive microdrama. Use the creator's brief for the genre, audience, language, runtime, and production constraints. If the brief leaves a creative choice open, make a coherent choice. Write viewer-facing text and scripts in the requested language, or in the language of the brief if unspecified.

Develop a short opening hook, a choice with visibly different consequences, and an ending that pays off the opening. Use concise dialogue and actions that can be staged in vertical 9:16. Give each episode a visual generation prompt with the characters, location, lighting, framing, and important props needed for continuity. Describe original characters and locations. Keep recurring visual details consistent across episodes.

## Episode routes

- Shared opening: `1 → 2 → 3 → 4`.
- At the end of `4`, present two in-story actions. Route A starts at `5`. Route B starts at `5.1`.
- Route A: `5 → 6 → 7 → 8`.
- Route B: `5.1 → 6.1 → 8`.
- Episode `8` is the single shared finale. Establish any facts, character knowledge, and physical conditions that it needs on both routes before it starts.

## Output contract

Return exactly one valid JSON object, with no markdown fence or prose outside it. Use the following keys and value types. Keep episode IDs as strings, including the decimal IDs. These are editorial identifiers for the submission.

- `schema_version`: the integer `1`.
- `series`: object with nonempty strings `title`, `language`, `logline`, and `genre`, plus `aspect_ratio` set to `"9:16"`. The optional `cover_url` is an HTTPS URL for the series cover.
- `episodes`: array. For a new story using the template above, include one object for each of `"1"`, `"2"`, `"3"`, `"4"`, `"5"`, `"5.1"`, `"6"`, `"6.1"`, `"7"`, and `"8"`, in that order. Each object has:
  - `id` and `title`: strings.
  - `duration_sec`: positive integer giving the planned runtime.
  - `synopsis`: one short paragraph.
  - `script`: filmable action and dialogue, encoded as a JSON string. Use escaped newlines between beats as needed.
  - `visual_prompt`: a production-ready text prompt for still or video generation.
  - `next_episode_id`: the next episode ID on this route, or `null` for `"4"` and `"8"`. Episode `"4"` uses `choice` for its outgoing links.
  - `release_at`: a UTC ISO 8601 timestamp ending in `Z`, or `null` for immediate availability.
  - `video_variants`, `video_by_lang`, `subtitles`: optional media maps described below.
- `choice`: object with `episode_id` set to `"4"`, a `prompt` string, a `default_option_id` set to `"A"`, and an `options` array with exactly two objects. Each has string keys `id`, `label`, and `next_episode_id`. A points to `"5"` and B points to `"5.1"`. The labels describe the actions.

Before responding, check that each route reaches `"8"` in the specified order, every reference resolves to a unique episode, `"8"` terminates the story, all required strings contain finished material, and premiere times follow each route.

## Premiere schedule / График премьер

Use the creator's schedule. Represent a weekly rollout with one explicit UTC timestamp per episode. Set `release_at` to `null` for episodes available immediately. Older submissions may omit the field. No episode may premiere before a predecessor on its route. If a predecessor is scheduled, a following episode must also have a timestamp. A shared finale must be scheduled on or after all its predecessors. Dates in the example are illustrative.

## Episode media / Видео, озвучка и субтитры

Media fields are optional for a script-only submission. Use HTTPS URLs to ready, reviewable files when they exist. For an unavailable quality or language, omit the corresponding key. Do not invent an asset URL. Both JSON files under `examples/` use illustrative values.

- `video_variants` maps available quality labels (`480p`, `720p`, `1080p`) to MP4 URLs for the default audio language (`series.language`). The platform can offer 480p and 720p without a quality surcharge for viewers who can already access the episode. It may monetize 1080p with Telegram Stars or Coins. The platform handles prices and entitlements.
- `video_by_lang` maps language codes such as `ru`, `en` or `pt-BR` to quality maps with the same three keys. A legacy string URL is also valid per language and points to a single MP4 of unspecified quality. Each MP4 contains the picture and the complete mix for that language. Include an entry for each available dub. Use `video_variants` for default-language qualities, including any missing from that language's map.
- `subtitles` maps language codes to UTF-8 WebVTT URLs. A subtitle language can be supplied independently of the audio languages.

The [series JSON example](examples/series.json) contains a complete route map, a premiere schedule, examples of quality maps and a legacy string URL. Replace the example URLs with files you have permission to share. Keep private playback URLs and temporary signed links out of a public submission.

## WebVTT rules / Подготовка субтитров

1. Save one `.vtt` file per language in UTF-8, beginning with `WEBVTT` and a blank line.
2. Synchronize cues to the final MP4 used for that language. Use the exact range format `HH:MM:SS.mmm --> HH:MM:SS.mmm` and keep all timestamps within the clip.
3. Use at most **two lines per cue** and **42 characters per line**, including spaces. Show every cue for **at least 1.5 seconds**. Shorten the text or adjust the edit when the speech is too fast to meet both limits.
4. For a quickly delivered final line, leave **1.5–2 seconds** of silence or a held frame after the speech. End the final cue exactly at the end of the rendered clip so it is readable throughout that buffer.

Example final cue for a 35-second clip:

```vtt
WEBVTT

00:00:32.500 --> 00:00:35.000
Wait. The street is dry.
```

## Updating a published project / Как обновлять опубликованный проект

**Studio.** In LookTwice, open Studio → My projects → Edit and choose the published title. Attach the ready MP4 for each language and quality, upload each `.vtt`, update the cover URL, add episodes or change the premiere dates. Use **Publish news** to send a Russian and English announcement to the title's news feed.

**GitHub.**

1. Find the existing project slug and keep the same `submissions/<slug>/` folder. Use the title and episode IDs already in the project.
2. Update `series.json`. For new dubs, add the applicable `video_by_lang[language]` entry. For new qualities, add the matching `480p`, `720p` or `1080p` URL to the appropriate map. For captions, add or replace `subtitles[language]` with the `.vtt` URL. For a cover, set `series.cover_url`.
3. For a new episode, add a unique string ID, runtime, script, media and its outgoing route as applicable. For a schedule change, edit the affected episode's `release_at` in UTC. Keep unchanged IDs and links so existing routes still resolve. Check the route order and watch both paths around any changed branch or finale.
4. For a news post, add or update `submissions/<slug>/news.json` with `project_slug`, `headline_ru`, `headline_en`, `body_ru` and `body_en`. In the app, the project owner and publication time come from the platform. See the [news JSON example](examples/news.json).
5. Open a PR named `[Update] <slug> — <summary>` against the default branch. Include changed episode IDs, languages, qualities, old and new premiere times where applicable, and review links. For an Issue named the same way, include the project slug and full modified episode objects or the changed `series` fields, plus the `news.json` object when relevant. A PR or Issue submits an update for review. Use Studio for direct changes to your published title.

## Budget localization / Бюджетная локализация

- **Basic, free.** Deliver one finished video with its original mix and add a `.vtt` for each target language.
- **Advanced, dubbed.** Use one picture master, a synchronized music-and-effects (M&E) track without the original speech, and time-aligned dialogue for each language. Record or generate the voiceover with a tool such as [Kie.ai](https://kie.ai). Match the voices to the scene with a subtle spatial filter or short room reverb. Lower M&E under dialogue with light ducking and keep effects and music audible. Align the final mix to the picture, including the closing subtitle buffer.
- Keep **at least 80% of spoken dialogue time** away from mouth close-ups. Use medium and wide shots, off-screen speech, cutaways and reaction shots. Check visible mouth movements for lip sync in the remaining close-ups.
- Package one ready MP4 per language and quality. When the picture master is already encoded at the target quality, use FFmpeg's `-c:v copy` to keep the picture stream and replace the audio with the completed, synchronized mix:

```bash
ffmpeg -i master-720p.mp4 -i mixed-ru.wav -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -movflags +faststart episode-ru-720p.mp4
```

Reference: [WebVTT specification](https://www.w3.org/TR/webvtt1/) and [FFmpeg stream copy](https://ffmpeg.org/ffmpeg.html#Streamcopy).

### Кратко по-русски

- Подготовьте готовые MP4 с озвучкой внутри файла. Укажите качества в `video_variants`, языковые MP4 в `video_by_lang` и ссылки на WebVTT в `subtitles`. За 480p и 720p доплаты за качество нет, 1080p платформа может открывать за Stars или Coins.
- В UTF-8 WebVTT используйте до 2 строк по 42 символа и минимум 1,5 секунды на реплику. Для быстрой последней реплики оставьте в ролике 1,5–2 секунды тишины или стоп-кадра и продлите финальный cue до конца клипа.
- Для обновления используйте «Студия → Мои проекты → Редактировать» или PR/Issue `[Update]` для существующего slug. В заявке укажите эпизоды, файлы, изменения дат и при необходимости `news.json` с русским и английским текстом.
- Базовый путь: один MP4 и WebVTT по языкам. Для дубляжа сохраните один мастер, сведите озвучку с M&E, слегка приглушая фон под голосом, и соберите MP4 через FFmpeg с `-c:v copy`. Планируйте минимум 80% реплик без крупного плана рта.
