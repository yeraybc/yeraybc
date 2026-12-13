<div align="center">

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=500&duration=1500&pause=500&color=00D9FF&center=true&vCenter=true&width=400&lines=Hello!;I'm+Yeray.)](https://git.io/typing-svg)

</div>

I'm Yeray, a final-year Applied Data Science student at UCM and Data Science Intern at Velle Capital, where data and AI are used to value distressed real estate.

### What I've built

🏆 **[Kuanto](https://kuantoapp.github.io/): 2nd prize, DataMad 2026** ([code](https://github.com/Kuantoapp/kuantoapp.github.io) · [UCM news](https://estudiosestadisticos.ucm.es/noticias/ganadores-de-datamad-hackathon-de-datos-abiertos))<br>
An economic model of the entire Madrid region. Enter your salary, household and workplace, and it works out how much money you'd have left each month in each of its 199 areas, a figure nobody publishes. More than 800 projects entered the [region's open-data competition](https://www.telemadrid.es/noticias/madrid/Madrid-lanza-DataMad-2026-el-concurso-que-reta-a-universitarios-a-crear-proyectos-con-inteligencia-artificial-y-datos-abiertos-0-2906109368--20260711115003.html), and Kuanto was one of the three that a blind jury gave its maximum score.
- **Economic engine.** I led the team of three and built the core: 2026 income tax and social security, rent, transport and living costs for every area. Each published figure can be traced to the official file it came from, stored with its date and SHA-256 hash.
- **AI engineering system.** I led the design of a multi-agent workflow where agents write the code and 8 specialised reviewers audit it, from tax rules and spatial analysis to security. CI blocks any merge without their verdict, on top of 650+ Python tests.
- **[Policy report](https://kuantoapp.github.io/informe.pdf).** I wrote the full 29-page technical report, addressed to the regional government's housing and transport staff: where people who work in Madrid can afford to live, what public aid changes and 8 recommendations to act on. It covers method, error margins and limits, and even explains the model we left out because it failed the acceptance rule we had set beforehand.

💼 **Velle Capital: models and AI agents for real estate valuation**<br>
I was cleared to run my own projects after 5 working days, when the usual wait is a month. Eleven weeks in, three are in production and the business uses them.
- **Predictive models.** I built two from scratch, for property tax and community fees, two yearly costs with no figure available per home. I handed them over ready for production, and my supervisor deployed them with barely any changes. Median error fell from 52.8% to between 13% and 17% for property tax, depending on the area, and from 50.3% to 30.1% for community fees, on held-out data opened only once. The fee's range holds the declared amount in 8 out of 10 homes, and I made each lookup over four times faster.
- **Geospatial data at scale (PySpark, Databricks).** I built the geocoder that works out where each listing really is when the ad doesn't say. The company uses it in its internal platform to see listings on the map, and every point says how precise it is. On the way I caught a silent error that placed homes in the wrong town without any warning.
- **AI agents (Claude Agent SDK, Claude Code).** Every client sends its data in a different layout, with its own column names, and matching it all by hand took an hour per batch. I proposed and built an agent that does it in 5 minutes with 98% of fields right. It remembers what it learns and passes doubtful cases to a person. I'm now running a multi-agent research system of my own design.
- **How I work.** In my first week I went through the whole workflow with my supervisor, found the bottlenecks and built my own harness around them: agents and skills that write, review and audit the code under rules set before seeing any result. It lets me move fast with care, and I answer for every figure.

🤖 **Claude x Talky Labs hackathon: 4th of 18 teams**<br>
12 hours to reconcile 1.9M bank transactions of a fictional multinational, working out which invoices each payment settles. I led the team of four: I proposed the plan and split the work by each person's background and strengths, so that nobody overlapped and everyone worked on what they do best. My data analysis added about 6 points over the baseline, and I then improved how the algorithm matches several payments to several invoices. We scored 95.78, less than a point behind the winners.

🏠 **[MadridDataHouse](https://github.com/yeraybc/MadridDataHouse): the project that got me hired** ([live app](https://yeraybc.shinyapps.io/MadridDataHouse/))<br>
Spatial machine learning that prices any home in Madrid, free and without asking for your details. I compared spatial econometrics with tuned Random Forest and XGBoost models: error fell 17.8% against a classic regression, with no spatial bias left in the residuals. Velle Capital saw my post about it and got in touch.

📊 **[Home Credit: what gives away a client who won't pay](https://github.com/yeraybc/home-credit-default-risk)**<br>
A full investigation into 31M rows of credit history, with a hypothesis, a statistical test and an effect size behind every decision.
- **Signal hidden in plain sight.** Debt and credit say nothing on their own. Divided by each other, they separate clients who default 5.6% of the time from those who default 18.6%.
- **Silent errors.** The obvious late-payment flag marked as clean 1,834 of the 3,334 clients who were late that very day. Filling missing history with zeros, the usual default, reversed the ranking of the variables.
- **Ready for a model.** 163 features from a reproducible pipeline that only learns from training data, with memory cut from 4.9 GB to 0.5 GB and 1,072 tests.

📄 **[Forecasting energy volatility](https://www.linkedin.com/feed/update/urn:li:activity:7506652202367848448/): research paper, in progress**<br>
Do neural networks beat a 4-coefficient model on Brent and natural gas? In my out-of-sample tests they don't. In gas, the simple model (HAR) cuts the forecast loss by 52.7% against GARCH. I'm preparing the paper for a journal while I study for the **FRM Part I**.

👉 More projects, with their metrics and the decisions behind them: **[yeraybenito.vercel.app](https://yeraybenito.vercel.app/)**

### Reach out to me!

> 📫 **Email me for collaborations or anything:** yera0304 [at] gmail [dot] com *(anti-spam format)*
>
> [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yeraybenit0) [![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=vercel&logoColor=white)](https://yeraybenito.vercel.app/)

### Skills

![Skills](https://skillicons.dev/icons?i=python,r,md,mysql,anaconda,vscode,colab,pytorch,sklearn,git&theme=light)

- **AI engineering:** Claude Agent SDK, Anthropic API (tool use), multi-agent systems with Claude Code (agents, skills, hooks, human checkpoints)
- **Data engineering:** PySpark, Databricks (Delta Lake, Workflows, Unity Catalog), SQL (top 1% in DataCamp's PostgreSQL analysis assessment), GitHub Actions
- **Modelling:** scikit-learn, XGBoost, PyTorch, SHAP, spatial econometrics, time series (ARIMA, GARCH, HAR)
- **Validation:** held-out samples, leave-one-region-out, cluster bootstrap, calibrated intervals, leakage checks

### GitHub Stats

<div align="center">

![Stats](https://github-readme-stats-fast.vercel.app/api?username=yeraybc&show_icons=true&theme=transparent&hide_border=true&hide_title=true)
 
</div>
