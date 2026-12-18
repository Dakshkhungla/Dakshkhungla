<!-- Daksh Khungla · Java backend developer · NSE mutual fund platform -->
<head>
  <meta name="google-site-verification" content="FIRe-N3bKUcoSsmLxGIy8twEzgFiniu0Ub7jYKk_tpY" />
</head>

# Daksh Khungla

Java backend developer. I work on the NSE mutual fund platform at NJ Technologies (NJ Group) in Surat: the backend behind orders, transactions and NAV, in Java 17 and Spring Boot.

The part I care about is what happens when something fails: a transfer that must not debit twice, a message that arrives twice, a process that dies between two writes. [Safesettle](https://github.com/Dakshkhungla/safesettle) is where I work that out in public.

## Work

- **NJ Technologies (NJ Group)**, Surat, since January 2026, intern then full time: Java 17, Spring Boot, Spring MVC, Spring Security and JWT, SQL, on the NSE mutual fund platform.
- **B.Tech, Information Technology**, Birla Vishvakarma Mahavidyalaya, Anand, 2026.

## Projects

**[Safesettle](https://github.com/Dakshkhungla/safesettle)** - a transfer engine built on one rule: every rupee debited is credited somewhere. One Postgres transaction per transfer, an outbox to Kafka, idempotency keys, and a chaos test that kills the database between the two legs. Java 17, Spring Boot, Postgres, Kafka, Redis.

**[RateLimiter](https://github.com/Dakshkhungla/RateLimiter)** - Spring Boot with Bucket4j: 10 requests a second per IP, 429 after that, and a Python client that hammers it to show the limit holding.

**[spring-boilerplate](https://github.com/Dakshkhungla/spring-boilerplate)** - the Spring Boot starting point I copy when I begin a new project.

**Arth AI** - a trading research platform I built for myself: Go API, React, Postgres, backtests on NSE bhavcopy data, paper trading only. Private repo.

## GitHub

![Daksh's most used languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Dakshkhungla&layout=compact&theme=default&hide_border=false&langs_count=10&exclude_repo=Dynamic-Portfolio-Website-PHP,Master-ASP.NET,Razorpay-Integration-PHP)

Language bytes across my public repos, leaving out three older repos whose bulk is bundled third-party assets.

![Daksh's GitHub streak](https://streak-stats.demolab.com/?user=Dakshkhungla&theme=default&hide_border=false)

## Elsewhere

[Portfolio](https://dakshkhungla.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/dakshkhungla/) · [dakshahir481@gmail.com](mailto:dakshahir481@gmail.com)
