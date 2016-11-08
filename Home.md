## What is Magnet?
Magnet is a [Ruby-On-Rails](http://rubyonrails.org) application that collects, filters (content moderation) and distributes contents posted on Social Networks.
This wiki is the main source of documentation for **developers** working with (or contributing to) the Magnet project.

#### Supported content sources
Posts are organized in *collections*, characterized by a set of communication channels (or *content feeds*) used to fetch contents from Social Networks.
- **Facebook channels**: can fetch contents directly posted in a page (or an page's album), or containing a mention to it
- **Twitter channels**: can fetch tweets containing an #hashtag, or posted by a particolar @user
- **Instagram channels**: can fetch posts containing an #hashtag, or posted by a particolar @user
- **Tumblr channels**: can fetch contents directly posted in a blog, or posts containing an #hashtag
- **RSS channels**: can fetch contents from a public RSS source

#### Content moderation options
Each *collection* can optionally have a distinct set of rules, used to decide whether each post should be directly accepted, rejected, or marked for human acknowledgement before being published.
These are some of the existing options:
- Require explicit manual approval for any post
- Discard text-only posts
- Discard posts containing an identical image
- Discard posts containing more than a certain number of hashtags
- Discard posts containing portions of text listed in a *stopword* set
- Set blacklists and whitelists of users

#### Contents distribution channels
Upon fetching and filtering, contents are then distributed to a number of output channels:
 - Web social walls
 - Mobile webviews
 - LCD walls
 - Rest APIs (custom embedding or native apps integrations)

## Getting started
Magnet is conceptually a pretty simple application, but needs a number of supporting services to run:
- A relational database, used to store users' credentials and collections metadata: MySQL 5 is the platform used both in development and production deployments. That said, any RDBMs supported by ActiveRecord should work out of the box (no custom queries in the code, as far as I can remember)
- Redis, used to execute asynchronous jobs: Magnet uses Sidekiq for async job processing, and Sidekiq-Cron for batch scheduling
- MongoDB, used to store the actual posts fetched from the various channels (feeds): MongoDB 3.2 is the platform used both in development and production deployments, right now. That said, MongoDB 2.6 is the minimum supported (tested) version, since posts belonging to each *content collection* are stored in a separate MongoDB collection, to avoid locking and keep indexes as small as possible
- Elasticsearch, optionally used to index posts and perform *queries-at-speed-of-light*: this is entirely optional, and is useful in cases of heavy manual content moderation, to speed up full-text queries against a large number of contents
- Logstash, optionally used to centralize logs: this is entirely optional as well, VERY useful when installing multiple Magnet nodes working in parallel

---
Next: [Basic setup](https://github.com/linucs/magnet/wiki/1.-Basic-setup)