# Renard privacy policy

Last updated: December 19, 2026

Browser extension. Shows a pixel-art fox on claude.ai, chatgpt.com, and sites
you add (or every site, with Every website on). Answers questions with your own
Anthropic, OpenAI, or Google Gemini account, or a built-in model on your
computer.

No Renard server. Nothing you type or read is sent to Renard's developer.

## What's sent

- Your question, straight from the browser to the provider you chose.
- With Read chat on, the page's conversation. On added sites the switch is
  called Read page and sends the page's visible text, title, and address
  (without query string, fragment, or path parameters). Button labels and most
  hidden text are left out. Long conversations are trimmed to the most recent
  part and long pages to the beginning, and Renard says when it trims.
- Images you attach: a screenshot of an area (camera button) or a pasted or
  dropped picture. Sent to your provider with that one question, scaled to at
  most 1568 px on the long side. Not attached while the built-in model is
  selected, since it reads text only.
- Your API key, only to its provider, to authenticate requests.

Read chat starts on. Turning it off in the bubble is remembered.

The conversation or page text is read only when you send a question with Read
chat on. A screenshot is taken only after you click the camera and pick an
area, with the fox and bubble hidden first. Nothing is read in the background.
Renard does watch the page's layout and color theme to stay out of the site's
way and match light or dark mode. That is never sent anywhere.

With the built-in model, questions and chats stay on your computer (see
[Built-in model](#built-in-model)).

## Stored on your device

- Settings (provider, model, display options, added sites, fox position, bubble
  size, whether you've seen the tour) in the browser's extension storage. Not
  sent anywhere.
- Downloaded built-in model files, until you delete them in settings or
  uninstall.
- API key, unencrypted, in Renard's own database. Only its background script
  reads it. Websites and Renard's page scripts can't. Anyone with access to
  your browser profile could, as with most bring-your-own-key extensions.

Not stored: questions, answers, page content, images. A question and its answer
stay in the bubble until you clear it or reload the page. An attached image
that hasn't been sent stays until you remove it, clear the bubble, or reload.

## Built-in model

Gemma on your computer's graphics chip. Questions, the conversation it reads,
and answers are processed only on your device.

Model files download once from Hugging Face (huggingface.co), always at a fixed
published version of each model. Hugging Face gets an ordinary download
request, with none of your questions or chats. Gemma models are provided by
Google under their own terms.

## AI providers

Requests fall under each provider's terms and privacy policy:

- Anthropic: https://www.anthropic.com/legal/privacy
- OpenAI: https://openai.com/policies/privacy-policy
- Google Gemini API: https://ai.google.dev/gemini-api/terms

OpenAI requests set `store: false`, asking OpenAI not to store responses.

On the Gemini API's free tier, Google's terms let it use what you send and the
responses to improve its products, and human reviewers may read them. Paid
Gemini plans aren't used for product improvement.

Site and provider are independent. A chatgpt.com conversation can go to
Anthropic or Google, and a claude.ai one to OpenAI or Google.

## What the website can see

Your question, the answer, and the text box are in a separate extension frame.
Website scripts can't read or control it, so the site can't see what you type
into Renard or its answers. The site can tell Renard is there and where the fox
and bubble are. While you pick a screenshot area, it can see the pointer move
over Renard's overlay, like any mouse movement. The screenshot goes from the
browser to Renard without passing through the page. Your API key is never on
the page.

## What Renard doesn't do

No analytics, tracking, or advertising. Your data isn't sold, shared, or
transferred to anyone other than the provider you choose, and then only to
answer your question.

Runs only on claude.ai, chatgpt.com, chat.openai.com, and https sites you add
one at a time, or every https site with Every website on. On each, only if
you've turned it on. Even on every site, a page is read only when you send a
question with Read page on.

## Permissions

- Storage: settings and API key on your device.
- Unlimited storage: keeps the built-in model's files when the browser runs low
  on space.
- Offscreen documents (Chrome only): runs the built-in model in a hidden
  extension page with access to the graphics chip.
- claude.ai, chatgpt.com, chat.openai.com: show the fox, and read the
  conversation when you ask with Read chat on.
- Scripting, active tab, optional access to other sites: turning Renard on for
  a site from the toolbar menu asks for access to that one site and shows the
  fox there. Removing the site gives the access back. Every website asks for
  access to all https sites and shows the fox on each. Turning it off stops
  Renard on sites you didn't add. Firefox gives that access back. Chrome keeps
  it until you remove it in its extension settings.
- api.anthropic.com, api.openai.com, generativelanguage.googleapis.com: send
  your question to the provider you chose.
- Optional access to all websites, requested on the first camera click.
  Browsers allow an extension to take screenshots only with this access.
  Renard uses it to capture the area you choose, when you choose it. Unless
  Every website is on, it doesn't make Renard run on any other site. You can
  take it back in the browser's extension settings. Pasting or dropping an
  image works without it.

## Removing your data

Remove your API key or delete model files in settings at any time.
Uninstalling deletes Renard's settings and key from your browser. Anything
already sent to a provider falls under that provider's policy.

## Contact

Questions about this policy or Renard's data handling:
https://github.com/YeziShanYang/renard-companion/issues
