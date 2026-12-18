# Reactive Resume Schema Reference

Snapshot of `resumeDataSchema`. For the current schema, use the canonical URL below.

Canonical schema: https://rxresu.me/schema.json

## Required top-level fields

`picture`, `basics`, `summary`, `sections`, `customSections`, and `metadata`

## Union variant shapes

Choose one coherent shape for each union value. Required fields are local to that variant; optional fields remain in the field catalog.

In both tables, `D` stands for each declared `dates` path, including `sections.experience.items[].roles[].dates`. Use the selected variant at that path.

| Path | Type/variant | Item schema | Representative required shape |
| --- | --- | --- | --- |
| `D.start` | variant 1 | — | `string` |
| `D.start` | variant 2 | — | `null` |
| `D.end` | variant 1 | — | `string` |
| `D.end` | variant 2 | — | `null` |
| `customSections[]` | `summary` | `summaryItemSchema` | `{ id, hidden, content }` |
| `customSections[]` | `profiles` | `profileItemSchema` | `{ id, hidden, icon, iconColor, network, username, website }` |
| `customSections[]` | `experience` | `experienceItemSchema` | `{ id, hidden, company, position, location, period, website, description, roles }` |
| `customSections[]` | `education` | `educationItemSchema` | `{ id, hidden, school, degree, area, grade, location, period, website, description }` |
| `customSections[]` | `projects` | `projectItemSchema` | `{ id, hidden, name, period, website, description }` |
| `customSections[]` | `skills` | `skillItemSchema` | `{ id, hidden, icon, iconColor, name, proficiency, level, keywords }` |
| `customSections[]` | `languages` | `languageItemSchema` | `{ id, hidden, language, fluency, level }` |
| `customSections[]` | `interests` | `interestItemSchema` | `{ id, hidden, icon, iconColor, name, keywords }` |
| `customSections[]` | `awards` | `awardItemSchema` | `{ id, hidden, title, awarder, date, website, description }` |
| `customSections[]` | `certifications` | `certificationItemSchema` | `{ id, hidden, title, issuer, date, website, description }` |
| `customSections[]` | `publications` | `publicationItemSchema` | `{ id, hidden, title, publisher, date, website, description }` |
| `customSections[]` | `volunteer` | `volunteerItemSchema` | `{ id, hidden, organization, location, period, website, description }` |
| `customSections[]` | `references` | `referenceItemSchema` | `{ id, hidden, name, position, website, phone, description }` |
| `customSections[]` | `cover-letter` | `coverLetterItemSchema` | `{ id, hidden, recipient, content }` |

## Field catalog

| Path | Type | Required | Constraints and default | Description |
| --- | --- | --- | --- | --- |
| `picture` | `object` | yes | — | Configuration for photograph displayed on the resume |
| `picture.hidden` | `boolean` | yes | — | Whether to hide the picture from the resume. |
| `picture.fit` | `string` | no | enum: ["cover","contain"]; default: "cover" | How the picture fits its frame: cover crops overflow, while contain preserves the whole image. |
| `picture.url` | `string` | yes | — | The URL to the picture to display on the resume. Prefer local app-served paths (for example /uploads/...) populated via upload. |
| `picture.size` | `number` | yes | minimum: 32; maximum: 512 | The size of the picture to display on the resume, defined in points (pt). |
| `picture.rotation` | `number` | yes | minimum: 0; maximum: 360 | The rotation of the picture to display on the resume, defined in degrees (°). |
| `picture.aspectRatio` | `number` | yes | minimum: 0.5; maximum: 2.5 | The aspect ratio of the picture to display on the resume, defined as width / height (e.g. 1.5 for 1.5:1 or 0.5 for 1:2). |
| `picture.borderRadius` | `number` | yes | minimum: 0; maximum: 100 | The border radius of the picture to display on the resume, defined in points (pt). |
| `picture.borderColor` | `string` | yes | — | The color of the border of the picture to display on the resume, defined as rgba(r, g, b, a). |
| `picture.borderWidth` | `number` | yes | minimum: 0 | The width of the border of the picture to display on the resume, defined in points (pt). |
| `picture.shadowColor` | `string` | yes | — | The color of the shadow of the picture to display on the resume, defined as rgba(r, g, b, a). |
| `picture.shadowWidth` | `number` | yes | minimum: 0 | The width of the shadow of the picture to display on the resume, defined in points (pt). |
| `basics` | `object` | yes | — | Basic information about the author, such as name, email, phone, location, and website |
| `basics.name` | `string` | yes | — | The full name of the author of the resume. |
| `basics.headline` | `string` | yes | — | The headline of the author of the resume. |
| `basics.email` | `string` | yes | — | The email address of the author of the resume. |
| `basics.phone` | `string` | yes | — | The phone number of the author of the resume. |
| `basics.location` | `string` | yes | — | The location of the author of the resume. |
| `basics.website` | `object` | yes | — | The website of the author of the resume. |
| `basics.website.url` | `string` | yes | — | The URL to show as a link. Must be a valid URL with a protocol (http:// or https://). |
| `basics.website.label` | `string` | yes | — | The label to display for the URL. Leave blank to display the URL as-is. |
| `basics.customFields` | `array` | yes | — | The custom fields to display on the resume. |
| `basics.customFields[]` | `object` | — | — | — |
| `basics.customFields[].id` | `string` | yes | — | The unique identifier for the custom field. Usually generated as a UUID. |
| `basics.customFields[].icon` | `string` | yes | — | The icon to display for the custom field. Must be a valid icon name from @phosphor-icons/web icon set, or an empty string to hide. Default to '' (empty string) when unsure which icons are available. |
| `basics.customFields[].text` | `string` | yes | — | The text to display for the custom field. |
| `basics.customFields[].link` | `string` | yes | default: "" | If the custom field should be a link, the URL to link to. |
| `summary` | `object` | yes | — | Summary section of the resume, useful for a short bio or introduction |
| `summary.title` | `string` | yes | — | The title of the summary of the resume. |
| `summary.icon` | `string` | yes | default: "" | Phosphor icon name to display before the summary section title in the PDF output. Empty string uses the default summary icon; 'none' hides the icon. |
| `summary.columns` | `integer` | yes | minimum: 1; maximum: 6; default: 1 | The number of columns the summary should span across. |
| `summary.hidden` | `boolean` | yes | — | Whether to hide the summary from the resume. |
| `summary.showHeading` | `boolean` | no | default: true | Whether to show the summary heading, icon, and decoration while retaining summary content. |
| `summary.keepTogether` | `boolean` | yes | default: false | If true, the summary is kept on a single page instead of splitting across a page break. |
| `summary.startOnNewPage` | `boolean` | yes | default: false | If true, the summary always begins on a new page. |
| `summary.content` | `string` | yes | — | The content of the summary of the resume. This should be a HTML-formatted string. |
| `sections` | `object` | yes | — | Various sections of the resume, such as experience, education, projects, etc. |

### Built-in sections

Read these rows together with the section-specific fields below. Symbols stand for paths, never literal JSON keys.

- `S` is each of the 12 objects directly under `sections`. For example, `S.columns` includes `sections.projects.columns`.
- `S.items[]` describes an item, not a nested role. Each section keeps its own `items` row below.
- `D` is a declared date object. Apply all its children when present. For example, `D.start` includes `sections.experience.items[].roles[].dates.start`.
- `W` is each declared `website` under `sections`. Keep the default and requirement from its own row. Apply all three children there.

| Path | Type | Required | Constraints and default | Description |
| --- | --- | --- | --- | --- |
| `S.title` | `string` | yes | — | The title of the section. |
| `S.icon` | `string` | yes | default: "" | Phosphor icon name to display before the section title in the PDF output. Empty string uses the default section icon; 'none' hides the icon. |
| `S.columns` | `integer` | yes | minimum: 1; maximum: 6; default: 1 | The number of columns the section should span across. |
| `S.hidden` | `boolean` | yes | — | Whether to hide the section from the resume. |
| `S.showHeading` | `boolean` | no | default: true | Whether to show the section heading, icon, and decoration while retaining section content. |
| `S.keepTogether` | `boolean` | yes | default: false | If true, the section is kept on a single page instead of splitting across a page break. |
| `S.startOnNewPage` | `boolean` | yes | default: false | If true, the section always begins on a new page. |
| `S.items[]` | `object` | — | — | — |
| `S.items[].id` | `string` | yes | — | The unique identifier for the item. Usually generated as a UUID. |
| `S.items[].hidden` | `boolean` | yes | — | Whether to hide the item from the resume. |
| `D` | `object` | no | — | Structured dates. Write these rather than the legacy text field (`period` or `date`), which is kept in sync from them. |
| `D.start` | `string or null` | yes | default: null | When it started, or the date itself for single-date entries (awards, certifications, publications). |
| `D.start` | `string` | yes (variant 1 at D.start) | — | A year ("2022") or a year and month ("2022-03"). |
| `D.start` | `null` | yes (variant 2 at D.start) | — | — |
| `D.end` | `string or null` | yes | default: null | When it ended. Null while ongoing or for single dates. |
| `D.end` | `string` | yes (variant 1 at D.end) | — | A year ("2022") or a year and month ("2022-03"). |
| `D.end` | `null` | yes (variant 2 at D.end) | — | — |
| `D.present` | `boolean` | yes | default: false | Whether it's ongoing, printed as 'Present'. |
| `D.expected` | `boolean` | no | — | Whether the end date is still to come, such as a degree in progress: printed as 'Expected May 2027'. Ignored while present is true. |
| `D.raw` | `string` | no | — | Custom date text, also used for imported text that could not be read exactly. Printed verbatim, overriding start/end formatting. Preserve it when editing other fields; remove it only when the user chooses preset date fields. |
| `W.url` | `string` | yes | — | The URL to show as a link. Must be a valid URL with a protocol (http:// or https://). |
| `W.label` | `string` | yes | — | The label to display for the URL. Leave blank to display the URL as-is. |
| `W.inlineLink` | `boolean` | yes | default: false | If true, the website URL is rendered as a hyperlink on the title instead of a separate link at the bottom. |

### Section-specific fields

| Path | Type | Required | Constraints and default | Description |
| --- | --- | --- | --- | --- |
| `sections.profiles` | `object` | yes | — | The section to display the profiles of the author. |
| `sections.profiles.items` | `array` | yes | — | The items to display in the profiles section. |
| `sections.profiles.items[].icon` | `string` | yes | — | The icon to display for the custom field. Must be a valid icon name from @phosphor-icons/web icon set, or an empty string to hide. Default to '' (empty string) when unsure which icons are available. |
| `sections.profiles.items[].iconColor` | `string` | yes | default: "" | Custom color for the icon, defined as rgba(r, g, b, a). Leave blank to use the template default icon color. |
| `sections.profiles.items[].network` | `string` | yes | — | The name of the network or platform. Empty while the entry is a draft, which isn't printed. |
| `sections.profiles.items[].username` | `string` | yes | — | The username of the author on the network or platform. |
| `sections.profiles.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The link to the profile of the author on the network or platform, if any. |
| `sections.experience` | `object` | yes | — | The section to display the experience of the author. |
| `sections.experience.items` | `array` | yes | — | The items to display in the experience section. |
| `sections.experience.items[].company` | `string` | yes | — | The name of the company or organization. Empty while the entry is a draft, which isn't printed. |
| `sections.experience.items[].position` | `string` | yes | — | The position held at the company or organization. Used when there is only a single role. If multiple roles are provided in the 'roles' field, this serves as a summary title or can be left blank. |
| `sections.experience.items[].location` | `string` | yes | — | The location of the company or organization. |
| `sections.experience.items[].period` | `string` | yes | — | The overall period of time at the company, as text. When multiple roles are used, this should reflect the total tenure. Written from `dates` on every save; write `dates` instead. |
| `sections.experience.items[].dates` | `D` | no | — | — |
| `sections.experience.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The website of the company or organization, if any. |
| `sections.experience.items[].description` | `string` | yes | — | The description of the experience. This should be a HTML-formatted string. |
| `sections.experience.items[].roles` | `array` | yes | default: [] | List of individual roles held at this company to show career progression. |
| `sections.experience.items[].roles[]` | `object` | — | — | — |
| `sections.experience.items[].roles[].id` | `string` | yes | — | The unique identifier for the role. Usually generated as a UUID. |
| `sections.experience.items[].roles[].position` | `string` | yes | — | The position or job title for this role. |
| `sections.experience.items[].roles[].period` | `string` | yes | — | The period of time this role was held, as text. Written from `dates` on every save; write `dates` instead. |
| `sections.experience.items[].roles[].dates` | `D` | no | — | — |
| `sections.experience.items[].roles[].description` | `string` | yes | — | The description of this specific role. This should be a HTML-formatted string. |
| `sections.education` | `object` | yes | — | The section to display the education of the author. |
| `sections.education.items` | `array` | yes | — | The items to display in the education section. |
| `sections.education.items[].school` | `string` | yes | — | The name of the school or institution. Empty while the entry is a draft, which isn't printed. |
| `sections.education.items[].degree` | `string` | yes | — | The degree or qualification obtained. |
| `sections.education.items[].area` | `string` | yes | — | The area of study or specialization. |
| `sections.education.items[].grade` | `string` | yes | — | The grade or score achieved. |
| `sections.education.items[].location` | `string` | yes | — | The location of the school or institution. |
| `sections.education.items[].period` | `string` | yes | — | The period of time the education was obtained over, as text. Written from `dates` on every save; write `dates` instead. |
| `sections.education.items[].dates` | `D` | no | — | — |
| `sections.education.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The website of the school or institution, if any. |
| `sections.education.items[].description` | `string` | yes | — | The description of the education. This should be a HTML-formatted string. |
| `sections.projects` | `object` | yes | — | The section to display the projects of the author. |
| `sections.projects.items` | `array` | yes | — | The items to display in the projects section. |
| `sections.projects.items[].name` | `string` | yes | — | The name of the project. Empty while the entry is a draft, which isn't printed. |
| `sections.projects.items[].period` | `string` | yes | — | The period of time the project was worked on, as text. Written from `dates` on every save; write `dates` instead. |
| `sections.projects.items[].dates` | `D` | no | — | — |
| `sections.projects.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The link to the project, if any. |
| `sections.projects.items[].description` | `string` | yes | — | The description of the project. This should be a HTML-formatted string. |
| `sections.skills` | `object` | yes | — | The section to display the skills of the author. |
| `sections.skills.items` | `array` | yes | — | The items to display in the skills section. |
| `sections.skills.items[].icon` | `string` | yes | — | The icon to display for the custom field. Must be a valid icon name from @phosphor-icons/web icon set, or an empty string to hide. Default to '' (empty string) when unsure which icons are available. |
| `sections.skills.items[].iconColor` | `string` | yes | default: "" | Custom color for the icon, defined as rgba(r, g, b, a). Leave blank to use the template default icon color. |
| `sections.skills.items[].name` | `string` | yes | — | The name of the skill. Empty while the entry is a draft, which isn't printed. |
| `sections.skills.items[].proficiency` | `string` | yes | — | The proficiency level of the skill. Can be any text, such as 'Beginner', 'Intermediate', 'Advanced', etc. |
| `sections.skills.items[].level` | `number` | yes | minimum: 0; maximum: 5; default: 0 | The proficiency level of the skill, defined as a number between 0 and 5. If set to 0, the icons displaying the level will be hidden. |
| `sections.skills.items[].keywords` | `array` | yes | default: [] | The keywords associated with the skill, if any. These are displayed as tags below the name. |
| `sections.skills.items[].keywords[]` | `string` | — | — | — |
| `sections.skills.keywordLayout` | `string` | no | enum: ["inline","list"]; default: "inline" | How skill keywords are displayed: inline separated by commas, or one bullet per keyword. |
| `sections.skills.layout` | `string` | no | enum: ["default","inline"]; default: "default" | The layout style for skill items. 'inline' places item fields next to name |
| `sections.languages` | `object` | yes | — | The section to display the languages of the author. |
| `sections.languages.items` | `array` | yes | — | The items to display in the languages section. |
| `sections.languages.items[].language` | `string` | yes | — | The name of the language the author knows. Empty while the entry is a draft, which isn't printed. |
| `sections.languages.items[].fluency` | `string` | yes | — | The fluency level of the language. Can be any text, such as 'Native', 'Fluent', 'Conversational', etc. or can also be a CEFR level (A1, A2, B1, B2, C1, C2). |
| `sections.languages.items[].level` | `number` | yes | minimum: 0; maximum: 5; default: 0 | The proficiency level of the language, defined as a number between 0 and 5. If set to 0, the icons displaying the level will be hidden. |
| `sections.interests` | `object` | yes | — | The section to display the interests of the author. |
| `sections.interests.items` | `array` | yes | — | The items to display in the interests section. |
| `sections.interests.items[].icon` | `string` | yes | — | The icon to display for the custom field. Must be a valid icon name from @phosphor-icons/web icon set, or an empty string to hide. Default to '' (empty string) when unsure which icons are available. |
| `sections.interests.items[].iconColor` | `string` | yes | default: "" | Custom color for the icon, defined as rgba(r, g, b, a). Leave blank to use the template default icon color. |
| `sections.interests.items[].name` | `string` | yes | — | The name of the interest/hobby. Empty while the entry is a draft, which isn't printed. |
| `sections.interests.items[].keywords` | `array` | yes | default: [] | The keywords associated with the interest/hobby, if any. These are displayed as tags below the name. |
| `sections.interests.items[].keywords[]` | `string` | — | — | — |
| `sections.awards` | `object` | yes | — | The section to display the awards of the author. |
| `sections.awards.items` | `array` | yes | — | The items to display in the awards section. |
| `sections.awards.items[].title` | `string` | yes | — | The title of the award. Empty while the entry is a draft, which isn't printed. |
| `sections.awards.items[].awarder` | `string` | yes | — | The awarder of the award. |
| `sections.awards.items[].date` | `string` | yes | — | The date when the award was received, as text. Written from `dates` on every save; write `dates` instead. |
| `sections.awards.items[].dates` | `D` | no | — | — |
| `sections.awards.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The website of the award, if any. |
| `sections.awards.items[].description` | `string` | yes | — | The description of the award. This should be a HTML-formatted string. |
| `sections.certifications` | `object` | yes | — | The section to display the certifications of the author. |
| `sections.certifications.items` | `array` | yes | — | The items to display in the certifications section. |
| `sections.certifications.items[].title` | `string` | yes | — | The title of the certification. Empty while the entry is a draft, which isn't printed. |
| `sections.certifications.items[].issuer` | `string` | yes | — | The issuer of the certification. |
| `sections.certifications.items[].date` | `string` | yes | — | The date when the certification was received, as text. Written from `dates` on every save; write `dates` instead. |
| `sections.certifications.items[].dates` | `D` | no | — | — |
| `sections.certifications.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The website of the certification, if any. |
| `sections.certifications.items[].description` | `string` | yes | — | The description of the certification. This should be a HTML-formatted string. |
| `sections.publications` | `object` | yes | — | The section to display the publications of the author. |
| `sections.publications.items` | `array` | yes | — | The items to display in the publications section. |
| `sections.publications.items[].title` | `string` | yes | — | The title of the publication. Empty while the entry is a draft, which isn't printed. |
| `sections.publications.items[].publisher` | `string` | yes | — | The publisher of the publication. |
| `sections.publications.items[].date` | `string` | yes | — | The date when the publication was published, as text. Written from `dates` on every save; write `dates` instead. |
| `sections.publications.items[].dates` | `D` | no | — | — |
| `sections.publications.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The link to the publication, if any. |
| `sections.publications.items[].description` | `string` | yes | — | The description of the publication. This should be a HTML-formatted string. |
| `sections.volunteer` | `object` | yes | — | The section to display the volunteer experience of the author. |
| `sections.volunteer.items` | `array` | yes | — | The items to display in the volunteer section. |
| `sections.volunteer.items[].organization` | `string` | yes | — | The name of the organization or company. Empty while the entry is a draft, which isn't printed. |
| `sections.volunteer.items[].location` | `string` | yes | — | The location of the organization or company. |
| `sections.volunteer.items[].period` | `string` | yes | — | The period of time the author was volunteered at the organization or company, as text. Written from `dates` on every save; write `dates` instead. |
| `sections.volunteer.items[].dates` | `D` | no | — | — |
| `sections.volunteer.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The link to the organization or company, if any. |
| `sections.volunteer.items[].description` | `string` | yes | — | The description of the volunteer experience. This should be a HTML-formatted string. |
| `sections.references` | `object` | yes | — | The section to display the references of the author. |
| `sections.references.items` | `array` | yes | — | The items to display in the references section. |
| `sections.references.items[].name` | `string` | yes | — | The name of the reference, or a note such as 'Available upon request'. Empty while the entry is a draft, which isn't printed. |
| `sections.references.items[].position` | `string` | yes | — | The position or job title of the reference. |
| `sections.references.items[].website` | `object` | yes | default: {"url":"","label":"","inlineLink":false} | The website or LinkedIn profile of the reference, if any. |
| `sections.references.items[].phone` | `string` | yes | — | The phone number of the reference. |
| `sections.references.items[].description` | `string` | yes | — | The description of the reference. Can be used to display a quote, a testimonial, etc. This should be a HTML-formatted string. |
| `customSections` | `array` | yes | — | Custom sections of the resume, such as a custom section for notes, etc. |

## Custom sections

Choose the `type` and matching item schema in **Union variant shapes**. Every type uses the section and item fields below. Apply only the matching `keywordLayout` row. Emit it only for `skills`. Other types show `any` in this snapshot because the server discards that setting.

For each type except `summary` and `cover-letter`, use all the `sections.<type>.items[]` rows in **Field catalog** for `customSections[].items[]`. Replace that prefix throughout, including nested roles, paths in variant conditions, and date alternatives. Keep every required flag, default and constraint. For example, `customSections[]` of type `awards` uses `sections.awards.items[]`. Only the items follow that mapping. The section fields come from the table below. Include the shared item, date and website fields where applicable. Do not copy built-in section settings.

| Path | Type | Required | Constraints and default | Description |
| --- | --- | --- | --- | --- |
| `customSections[]` | `object` | — | — | — |
| `customSections[].title` | `string` | yes | — | The title of the section. |
| `customSections[].icon` | `string` | yes | default: "" | Phosphor icon name to display before the section title in the PDF output. Empty string uses the default section icon; 'none' hides the icon. |
| `customSections[].columns` | `integer` | yes | minimum: 1; maximum: 6; default: 1 | The number of columns the section should span across. |
| `customSections[].hidden` | `boolean` | yes | — | Whether to hide the section from the resume. |
| `customSections[].showHeading` | `boolean` | no | default: true | Whether to show the section heading, icon, and decoration while retaining section content. |
| `customSections[].keepTogether` | `boolean` | yes | default: false | If true, the section is kept on a single page instead of splitting across a page break. |
| `customSections[].startOnNewPage` | `boolean` | yes | default: false | If true, the section always begins on a new page. |
| `customSections[].keywordLayout` | `string` | no (skills) | enum: ["inline","list"]; default: "inline" | How skill keywords are displayed: inline separated by commas, or one bullet per keyword. |
| `customSections[].keywordLayout` | `any` | no (all other types) | — | — |
| `customSections[].id` | `string` | yes | — | The unique identifier for the custom section. Usually generated as a UUID. |
| `customSections[].type` | `string` | yes | — | The type of items this custom section contains. Determines which item schema and form fields to use. |
| `customSections[].items` | `array` | yes | — | The items to display in the custom section. Items follow the schema of the section type. |
| `customSections[].items[]` | `object` | — | — | — |
| `customSections[].items[].id` | `string` | yes | — | The unique identifier for the item. Usually generated as a UUID. |
| `customSections[].items[].hidden` | `boolean` | yes | — | Whether to hide the item from the resume. |

### Items found only in custom sections

For `summary` and `cover-letter` use the common fields above plus the rows for the selected type below. A cover letter also requires `recipient`.

| Path | Type | Required | Constraints and default | Description |
| --- | --- | --- | --- | --- |
| `customSections[].items[].content` | `string` | yes (summary) | — | The rich text content of the summary item. This should be a HTML-formatted string. |
| `customSections[].items[].recipient` | `string` | yes (cover-letter) | — | The recipient's address block as HTML (name, title, company, address, email). |
| `customSections[].items[].content` | `string` | yes (cover-letter) | — | The cover letter body as HTML (salutation, paragraphs, closing, signature). |

## Metadata fields

| Path | Type | Required | Constraints and default | Description |
| --- | --- | --- | --- | --- |
| `metadata` | `object` | yes | — | Metadata for the resume, such as template, layout, typography, etc. This section describes the overall design and appearance of the resume. |
| `metadata.template` | `string` | yes | enum: ["azurill","bronzor","chikorita","ditgar","ditto","gengar","glalie","kakuna","lapras","leafish","meowth","onyx","persian","pikachu","porygon","rhyhorn","scizor","smeargle"]; default: "onyx" | The template to use for the resume. Determines the overall design and appearance of the resume. |
| `metadata.layout` | `object` | yes | — | The layout of the resume. Determines the structure and arrangement of the sections on the resume. |
| `metadata.layout.sidebarWidth` | `number` | yes | minimum: 10; maximum: 50; default: 35 | The width of the sidebar column, defined as a percentage of the page width. |
| `metadata.layout.sidebarSide` | `string` | no | enum: ["left","right"] | Which side of the page the sidebar column sits on in two-column templates. When unset, each template uses its own side (and right-to-left resumes mirror it). |
| `metadata.layout.pages` | `array` | yes | — | The pages to display in the layout. |
| `metadata.layout.pages[]` | `object` | — | — | — |
| `metadata.layout.pages[].fullWidth` | `boolean` | yes | — | Whether the layout of the page should be full width. If true, the main column will span the entire width of the page. This means that there should be no items in the sidebar column. |
| `metadata.layout.pages[].main` | `array` | yes | — | The items to display in the main column of the page. A string array of section IDs (experience, education, projects, skills, languages, interests, awards, certifications, publications, volunteer, references, profiles, summary or UUIDs for custom sections). |
| `metadata.layout.pages[].main[]` | `string` | — | — | — |
| `metadata.layout.pages[].sidebar` | `array` | yes | — | The items to display in the sidebar column of the page. A string array of section IDs (experience, education, projects, skills, languages, interests, awards, certifications, publications, volunteer, references, profiles, summary or UUIDs for custom sections). |
| `metadata.layout.pages[].sidebar[]` | `string` | — | — | — |
| `metadata.page` | `object` | yes | — | The page settings of the resume. Determines the margins, format, and locale of the resume. |
| `metadata.page.gapX` | `number` | yes | minimum: 0 | The horizontal gap between the sections of the page, defined in points (pt). |
| `metadata.page.gapY` | `number` | yes | minimum: 0 | The vertical gap between the sections of the page, defined in points (pt). |
| `metadata.page.marginX` | `number` | yes | minimum: 0; maximum: 100; default: 14 | The horizontal margin of the page, defined in points (pt). |
| `metadata.page.marginY` | `number` | yes | minimum: 0; maximum: 100; default: 12 | The vertical margin of the page, defined in points (pt). |
| `metadata.page.format` | `string` | yes | enum: ["a4","letter","free-form"]; default: "a4" | The format of the page. Can be 'a4', 'letter', or 'free-form'. |
| `metadata.page.locale` | `string` | yes | default: "en-US" | The locale of the page. Used for displaying pre-translated section headings, if not overridden. |
| `metadata.page.dateFormat` | `string` | no | enum: ["short","long","numeric","iso"] | How dates print: 'short' (Mar 2022), 'long' (March 2022), 'numeric' (03/2022) or 'iso' (2022-03). When missing, it's read from how the dates were typed. |
| `metadata.page.hideLinkUnderline` | `boolean` | yes | default: false | Whether to hide the underlines of the links. |
| `metadata.page.hideIcons` | `boolean` | yes | default: false | Whether to hide the item-level icons (skills, profiles, interests). |
| `metadata.page.hideSectionIcons` | `boolean` | yes | default: true | Whether to hide the section heading icons displayed before section titles. |
| `metadata.design` | `object` | yes | — | The design settings of the resume. Determines the colors, level designs, and typography of the resume. |
| `metadata.design.level` | `object` | yes | — | — |
| `metadata.design.level.icon` | `string` | yes | — | The icon to display for the custom field. Must be a valid icon name from @phosphor-icons/web icon set, or an empty string to hide. Default to '' (empty string) when unsure which icons are available. |
| `metadata.design.level.type` | `string` | yes | enum: ["hidden","circle","square","rectangle","rectangle-full","progress-bar","icon"] | The type of the level design. 'hidden' will hide the level design, 'circle' will display a circle, 'square' will display a square, 'rectangle' will display a rectangle, 'rectangle-full' will display a full rectangle, 'progress-bar' will display a progress bar, and 'icon' will display an icon. If 'icon' is selected, the icon to display should be specified in the 'icon' field. |
| `metadata.design.colors` | `object` | yes | — | — |
| `metadata.design.colors.primary` | `string` | yes | — | The primary color of the design, defined as rgba(r, g, b, a). |
| `metadata.design.colors.text` | `string` | yes | — | The text color of the design, defined as rgba(r, g, b, a). Usually set to black: rgba(0, 0, 0, 1). |
| `metadata.design.colors.background` | `string` | yes | — | The background color of the design, defined as rgba(r, g, b, a). Usually set to white: rgba(255, 255, 255, 1). |
| `metadata.design.entry` | `object` | no | — | How entry headers are arranged and decorated. When missing, entries use the stacked layout. |
| `metadata.design.entry.layout` | `string` | yes | enum: ["stacked","inline","compact","date-column","eyebrow"]; default: "stacked" | How the header of each Experience, Education and Volunteer entry is arranged. 'stacked' is two rows (name and location, then role and date), 'inline' puts everything on one row, 'compact' puts the lead and the date on top with the rest grouped below, 'date-column' sets dates in a column on the left, and 'eyebrow' puts a small line above a larger lead. Dates also move to the left column for Projects, Awards, Certifications and Publications with 'date-column'. |
| `metadata.design.entry.lead` | `string` | yes | enum: ["organization","role"]; default: "organization" | Which comes first in Experience and Education entries: the organization (company, school) or the role (position, field of study). |
| `metadata.design.entry.accent` | `string` | yes | enum: ["none","rule","bar","band"]; default: "none" | Decoration in the accent color around each entry header: 'none', 'rule' (a line under it), 'bar' (a bar beside it) or 'band' (a tinted background). |
| `metadata.typography` | `object` | yes | — | The typography settings of the resume. Determines the fonts and sizes of the body and headings of the resume. |
| `metadata.typography.body` | `object` | yes | — | The typography for the body of the resume. |
| `metadata.typography.body.fontFamily` | `string` | yes | — | The family of the font to use. Must be a supported resume font. |
| `metadata.typography.body.fontWeights` | `array` | yes | default: ["400"] | The weight of the font, defined as a number between 100 and 900. Default to 400 when unsure if the weight is available in the font. |
| `metadata.typography.body.fontWeights[]` | `string` | — | enum: ["100","200","300","400","500","600","700","800","900"] | — |
| `metadata.typography.body.fontSize` | `number` | yes | minimum: 6; maximum: 24; default: 11 | The size of the font to use, defined in points (pt). |
| `metadata.typography.body.lineHeight` | `number` | yes | minimum: 0.5; maximum: 4; default: 1.5 | The line height of the font to use, defined as a multiplier of the font size (e.g. 1.5 for 1.5x). |
| `metadata.typography.heading` | `object` | yes | — | The typography for the headings of the resume. |
| `metadata.typography.heading.fontFamily` | `string` | yes | — | The family of the font to use. Must be a supported resume font. |
| `metadata.typography.heading.fontWeights` | `array` | yes | default: ["400"] | The weight of the font, defined as a number between 100 and 900. Default to 400 when unsure if the weight is available in the font. |
| `metadata.typography.heading.fontWeights[]` | `string` | — | enum: ["100","200","300","400","500","600","700","800","900"] | — |
| `metadata.typography.heading.fontSize` | `number` | yes | minimum: 6; maximum: 24; default: 11 | The size of the font to use, defined in points (pt). |
| `metadata.typography.heading.lineHeight` | `number` | yes | minimum: 0.5; maximum: 4; default: 1.5 | The line height of the font to use, defined as a multiplier of the font size (e.g. 1.5 for 1.5x). |
| `metadata.typography.hyphenation` | `boolean` | no | — | Enable automatic PDF hyphenation using the resume language. Defaults to false. |
| `metadata.notes` | `string` | yes | — | Personal notes for the resume. Can be used to add any additional information or instructions for the resume. These notes are not displayed on the resume, they are only visible to the author of the resume when editing the resume. This should be a HTML-formatted string. |
| `metadata.styleRules` | `array` | yes | — | Structured style rules that target semantic resume sections and slots for PDF rendering. |
| `metadata.styleRules[]` | `any` | — | — | — |
| `metadata.stylesheet` | `object` | no | — | — |
| `metadata.stylesheet.mode` | `string` | yes | enum: ["legacy","semantic"] | — |
| `metadata.stylesheet.source` | `object` | yes | — | — |
| `metadata.stylesheet.source.languageVersion` | `integer` | yes | exclusiveMinimum: 0; maximum: 9007199254740991 | — |
| `metadata.stylesheet.source.text` | `string` | yes | — | — |
| `metadata.web` | `object` | no | — | Settings for the resume's public web page, which uses the resume's template. Missing until the author changes them in Share. |
| `metadata.web.showCredit` | `boolean` | yes | default: true | Whether the web page shows the small 'Made with Reactive Resume' footer. |
| `metadata.check` | `object` | no | — | The author's Check choices for this resume. Not printed; missing until a choice is made. |
| `metadata.check.ignored` | `array` | yes | default: [] | Check issues the author chose to ignore, by issue key (the rule code and where it applies). |
| `metadata.check.ignored[]` | `string` | — | — | — |
| `metadata.check.hiddenTerms` | `array` | yes | default: [] | Job-posting terms the author hid from Job match as not true for them. |
| `metadata.check.hiddenTerms[]` | `string` | — | — | — |
