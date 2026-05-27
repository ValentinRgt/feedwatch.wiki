A catalog of known websites and their feed URLs, provided as a convenience to speed up adding new sources to FeedWatch. Inclusion here is not an endorsement — pick the ones that match your interests. The **Format** column indicates which FeedWatch format to use when creating the source:

- `RSS` — the site exposes a feed; the **URL** column is the feed URL, ready to paste into the source's *URL* field with format `XML`.
- `HTML` — no usable feed found; use the **URL** column as the page to scrape with format `HTML`, and configure XPath selectors as described in [html-scraping.md](html-scraping.md).

> Feed URLs are accurate at the time of writing but sites occasionally move or remove their feeds. If one returns 404, try `/feed`, `/rss`, `/atom.xml` or `/index.xml` at the site's root, or switch to HTML scraping.

## General tech news

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| Korben | French | RSS | https://korben.info/feed |
| Next | French | RSS | https://next.ink/feed |
| Numerama | French | RSS | https://www.numerama.com/feed |
| Le Monde Informatique | French | RSS | https://www.lemondeinformatique.fr/flux-rss/thematique/toutes-les-actualites/rss.xml |
| ZDNet France | French | RSS | https://www.zdnet.fr/feeds/rss/actualites |
| Frandroid | French | RSS | https://www.frandroid.com/feed |
| Clubic | French | RSS | https://www.clubic.com/feed/news.rss |
| Developpez.com | French | RSS | https://www.developpez.com/index/rss |
| Hacker News | English | RSS | https://news.ycombinator.com/rss |
| The Verge | English | RSS | https://www.theverge.com/rss/index.xml |
| Ars Technica | English | RSS | https://feeds.arstechnica.com/arstechnica/index |
| TechCrunch | English | RSS | https://techcrunch.com/feed |
| Wired | English | RSS | https://www.wired.com/feed/rss |

## Development

## Development

| Name | Language  | Format | URL |
| --- | --- | --- | --- |
| Dev.to (tag: webdev) | English | RSS | https://dev.to/feed/tag/webdev |
| Smashing Magazine | English | RSS | https://www.smashingmagazine.com/feed |
| CSS-Tricks | English | RSS | https://css-tricks.com/feed |
| Symfony Blog | English | RSS | https://feeds.feedburner.com/symfony/blog |
| PHP.Watch Articles | English | RSS | https://php.watch/feed/articles.xml |
| PHP.Watch News | English | RSS | https://php.watch/feed/news.xml |
| PHP.net News | English | RSS | https://news-web.php.net/ (multiple feeds, select one) |
| Laravel News | English | RSS | https://laravel-news.com/feed |
| React Blog | English | RSS | https://react.dev/rss.xml |
| Vue.js Blog | English | RSS | https://blog.vuejs.org/feed.rss |
| Node.js Blog | English | RSS | https://nodejs.org/en/feed/blog.xml |
| Go Blog | English | RSS | https://go.dev/blog/feed.atom |
| Rust Blog | English | RSS | https://blog.rust-lang.org/feed.xml |

## Cybersecurity

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| The Hacker News | English | RSS | https://feeds.feedburner.com/TheHackersNews |
| Krebs on Security | English | RSS | https://krebsonsecurity.com/feed |
| BleepingComputer | English | RSS | https://www.bleepingcomputer.com/feed |
| PortSwigger Research | English | RSS | https://portswigger.net/research/rss |
| CERT-FR | French | RSS | https://cert.ssi.gouv.fr/feed/ |
| Zataz | French | RSS | https://www.zataz.com/feed |

## AI / Machine Learning

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| Anthropic News | English | HTML | https://www.anthropic.com/news |
| OpenAI | English | RSS | https://openai.com/news/rss.xml |
| Google DeepMind Blog | English | HTML | https://deepmind.google/discover/blog |
| Mistral AI News | English | HTML | https://mistral.ai/news |
| Hugging Face Blog | English | RSS | https://huggingface.co/blog/feed.xml |
| The Batch | English | HTML | https://www.deeplearning.ai/the-batch |
| Import AI | English | RSS | https://importai.substack.com/feed |
| arXiv (cs.AI) | English | RSS | https://arxiv.org/rss/cs.AI |

## DevOps / Cloud / Infra

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| The New Stack | English | RSS | https://thenewstack.io/feed |
| InfoQ | English | RSS | https://feed.infoq.com |
| AWS News Blog | English | RSS | https://aws.amazon.com/blogs/aws/feed |
| Google Cloud Blog | English | RSS | https://cloudblog.withgoogle.com/rss |
| Kubernetes Blog | English | RSS | https://kubernetes.io/feed.xml |
| Docker Blog | English | RSS | https://www.docker.com/feed |
| CNCF Blog | English | RSS | https://www.cncf.io/feed |
| DevOps.com | English | RSS | https://devops.com/feed |
| Azure Updates | English | HTML | https://azure.microsoft.com/en-us/updates | 

## Templated feeds

Some platforms expose one feed per channel/user/tag. Substitute the placeholder:

| Platform | URL template |
| --- | --- |
| Dev.to (any tag) | `https://dev.to/feed/tag/<tag>` |
| Medium (any tag) | `https://medium.com/feed/tag/<tag>` |
| Medium (user) | `https://medium.com/feed/@<username>` |
| Medium (publication) | `https://medium.com/feed/<publication>` |
| Reddit (subreddit) | `https://www.reddit.com/r/<subreddit>/.rss` |
| YouTube (channel) | `https://www.youtube.com/feeds/videos.xml?channel_id=<channelId>` |
