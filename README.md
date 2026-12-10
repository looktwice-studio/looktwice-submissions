# LookTwice Submissions

[Русский](#русский) · [English](#english)

## Русский

LookTwice принимает заявки на оригинальные интерактивные микродрамы. Для первого просмотра достаточно сценария, JSON с маршрутами и короткого синопсиса.

### Подготовка фильма

1. Откройте [SKILL.md](SKILL.md) и передайте его Claude, ChatGPT, DeepSeek или Gemini как системную инструкцию либо первым сообщением.
2. Отдельным сообщением задайте логлайн, жанр, язык, целевую аудиторию, визуальный стиль и примерную длительность серии. Модель подготовит JSON со сценарием, подсказками для генерации кадров и двумя маршрутами просмотра.
3. Проверьте оба маршрута. После серии 4 зритель идёт либо по сериям 5 → 6 → 7, либо по 5.1 → 6.1. Оба маршрута приходят в серию 8. Проверьте, что в начале серии 8 персонажи, место и ключевые предметы согласованы с каждым маршрутом.
4. Если вы делаете видеочерновик, сгенерируйте ключевые кадры, анимируйте их и смонтируйте серии в вертикальном формате 9:16. Для персонажей используйте единые визуальные референсы. Проверьте права на видео, музыку, голоса и другие материалы. В заявке укажите, где использовали ИИ.

### Отправка

- **Pull Request.** Сделайте fork этого репозитория. Добавьте `submissions/<название-латиницей>/series.json` и `submissions/<название-латиницей>/README.md`. В README укажите название, логлайн, язык, статус производства, использованные инструменты и при наличии ссылку на доступный для просмотра монтаж. Откройте PR в основную ветку этого репозитория.
- **Issue.** Откройте Issue с заголовком `[Submission] Название`. Приложите те же сведения и JSON в блоке кода либо ссылку на файл. Ссылки на видео можно добавить в описание.

Issues и PR публичны. Перед публикацией проверьте, что заявка не содержит закрытых материалов, персональных данных и ключей API.

### Жалоба на нарушение авторских прав

Для открытого сообщения используйте [форму DMCA](https://github.com/looktwice-studio/looktwice-submissions/issues/new?template=dmca.yml). Для полного уведомления с контактными данными и подписью используйте кнопку DMCA в «Профиль → Контакты» в мини-приложении LookTwice. Полное уведомление также можно отправить на `dmca@looktwice.studio`.

## English

LookTwice accepts pitches for original interactive microdramas. A script, a JSON episode map, and a short synopsis are enough for an initial review.

### Make your film

1. Open [SKILL.md](SKILL.md) and give it to Claude, ChatGPT, DeepSeek, or Gemini as a system instruction or as your first message.
2. Send your logline, genre, language, target audience, visual style, and approximate episode length in a separate message. The model will produce JSON with a script, visual generation prompts, and two viewing paths.
3. Read both paths. After episode 4, viewers take either 5 → 6 → 7 or 5.1 → 6.1. Both paths lead to episode 8. Check that the characters, location, and key props at the start of episode 8 make sense from both paths.
4. For a video draft, generate keyframes, animate them, and edit the episodes in vertical 9:16. Reuse visual references for recurring characters. Check the rights to footage, music, voices, and other assets, and disclose where you used AI.

### Submit

- **Pull request.** Fork this repository. Add `submissions/<title-slug>/series.json` and `submissions/<title-slug>/README.md`. The README should include the title, logline, language, production status, tools used, and a viewable video link if available. Open a PR against this repository’s default branch.
- **Issue.** Open an issue titled `[Submission] Title`. Include the same details and either paste the JSON in a fenced code block or link to the file. Add video links to the description if available.

Issues and pull requests are public. Review the submission for private material, personal information, and API keys before you post.

### Copyright reports

Use the [DMCA form](https://github.com/looktwice-studio/looktwice-submissions/issues/new?template=dmca.yml) for a public heads-up. Send a complete notice with contact details and signature through the DMCA button under Profile → Contacts in the LookTwice Mini App. You may also email it to `dmca@looktwice.studio`.
