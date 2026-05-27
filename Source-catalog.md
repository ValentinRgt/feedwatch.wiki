A catalog of known websites and their feed URLs, provided as a convenience to speed up adding new sources to FeedWatch. Inclusion here is not an endorsement — pick the ones that match your interests. The **Format** column indicates which FeedWatch format to use when creating the source:

- `RSS` — the site exposes a feed; the **URL** column is the feed URL, ready to paste into the source's *URL* field with format `XML`.
- `HTML` — no usable feed found; use the **URL** column as the page to scrape with format `HTML`, and configure XPath selectors as described in [html-scraping.md](html-scraping.md).

> Feed URLs are accurate at the time of writing but sites occasionally move or remove their feeds. If one returns 404, try `/feed`, `/rss`, `/atom.xml` or `/index.xml` at the site's root, or switch to HTML scraping.

## General tech news

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| Korben | French | RSS - XML | https://korben.info/feed |
| Next | French | RSS - XML | https://next.ink/feed |
| Numerama | French | RSS - XML | https://www.numerama.com/feed |
| Le Monde Informatique | French | RSS - XML | https://www.lemondeinformatique.fr/flux-rss/thematique/toutes-les-actualites/rss.xml |
| ZDNet France | French | RSS - XML | https://www.zdnet.fr/feeds/rss/actualites |
| Frandroid | French | RSS - XML | https://www.frandroid.com/feed |
| Clubic | French | RSS - XML | https://www.clubic.com/feed/news.rss |
| Developpez.com | French | RSS - XML | https://www.developpez.com/index/rss |
| Hacker News | English | RSS - XML | https://news.ycombinator.com/rss |
| The Verge | English | RSS - Atom | https://www.theverge.com/rss/index.xml |
| Ars Technica | English | RSS - XML | https://feeds.arstechnica.com/arstechnica/index |
| TechCrunch | English | RSS - XML | https://techcrunch.com/feed |
| Wired | English | RSS  - XML | https://www.wired.com/feed/rss |

## Development

## Development

| Name | Language  | Format | URL |
| --- | --- | --- | --- |
| Dev.to (tag: webdev) | English | RSS - XML | https://dev.to/feed/tag/webdev |
| Smashing Magazine | English | RSS - XML | https://www.smashingmagazine.com/feed |
| CSS-Tricks | English | RSS - XML | https://css-tricks.com/feed |
| Symfony Blog | English | RSS - XML | https://feeds.feedburner.com/symfony/blog |
| PHP.Watch Articles | English | RSS - Atom | https://php.watch/feed/articles.xml |
| PHP.Watch News | English | RSS - Atom  | https://php.watch/feed/news.xml |
| PHP.net News | English | RSS - XML | https://news-web.php.net/ (multiple feeds, select one) |
| Laravel News | English | RSS - XML | https://laravel-news.com/feed |
| React Blog | English | RSS - XML | https://react.dev/rss.xml |
| Vue.js Blog | English | RSS - XML | https://blog.vuejs.org/feed.rss |
| Node.js Blog | English | RSS - XML | https://nodejs.org/en/feed/blog.xml |
| Go Blog | English | RSS - Atom | https://go.dev/blog/feed.atom |
| Rust Blog | English | RSS - Atom | https://blog.rust-lang.org/feed.xml |

## Cybersecurity

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| The Hacker News | English | RSS - XML | https://feeds.feedburner.com/TheHackersNews |
| Krebs on Security | English | RSS - XML | https://krebsonsecurity.com/feed |
| BleepingComputer | English | RSS - XML | https://www.bleepingcomputer.com/feed |
| PortSwigger Research | English | RSS - XML | https://portswigger.net/research/rss |
| CERT-FR | French | RSS - XML | https://cert.ssi.gouv.fr/feed/ |
| Zataz | French | RSS - XML | https://www.zataz.com/feed |

## AI / Machine Learning

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| Anthropic News | English | HTML | https://www.anthropic.com/news |
| OpenAI | English | RSS - XML | https://openai.com/news/rss.xml |
| Google DeepMind Blog | English | HTML | https://deepmind.google/discover/blog |
| Mistral AI News | English | HTML | https://mistral.ai/news |
| Hugging Face Blog | English | RSS - XML | https://huggingface.co/blog/feed.xml |
| The Batch | English | HTML | https://www.deeplearning.ai/the-batch |
| Import AI | English | RSS - XML | https://importai.substack.com/feed |
| arXiv (cs.AI) | English | RSS - XML | https://arxiv.org/rss/cs.AI |

## DevOps / Cloud / Infra

| Name | Language | Format | URL |
| --- | --- | --- | --- |
| The New Stack | English | RSS - XML | https://thenewstack.io/feed |
| InfoQ | English | RSS - XML | https://feed.infoq.com |
| AWS News Blog | English | RSS - XML | https://aws.amazon.com/blogs/aws/feed |
| Google Cloud Blog | English | RSS - XML | https://cloudblog.withgoogle.com/rss |
| Kubernetes Blog | English | RSS - XML | https://kubernetes.io/feed.xml |
| Docker Blog | English | RSS - XML | https://www.docker.com/feed |
| CNCF Blog | English | RSS - XML | https://www.cncf.io/feed |
| DevOps.com | English | RSS - XML | https://devops.com/feed |
| Azure Updates | English | RSS - XML | https://www.microsoft.com/releasecommunications/api/v2/azure/rss | 

## Templated feeds

Some platforms expose one feed per channel/user/tag. Substitute the placeholder:

| Platform | Format | URL template |
| --- | --- | --- |
| Dev.to (any tag) | RSS - XML | `https://dev.to/feed/tag/<tag>` |
| Medium (any tag) | RSS - XML | `https://medium.com/feed/tag/<tag>` |
| Medium (user) | RSS - XML | `https://medium.com/feed/@<username>` |
| Medium (publication) | RSS - XML | `https://medium.com/feed/<publication>` |
| Reddit (subreddit) | RSS - Atom | `https://www.reddit.com/r/<subreddit>/.rss` |
| YouTube (channel) | RSS - Atom | `https://www.youtube.com/feeds/videos.xml?channel_id=<channelId>` |
