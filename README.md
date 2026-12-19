<p align="center">
  <img alt="Update jobs" src="https://github.com/venkatsubash2003/Jobs4Me_Live/actions/workflows/update-jobs.yml/badge.svg">
</p>

<h1 align="center">Jobs4Me Live</h1>

<p align="center">
  Resume-aware job radar for early-career AI, machine learning, data science, analytics, and software engineering roles in the United States.
</p>

<!-- METRICS:START -->
<table align="center">
  <tr>
    <td align="center"><strong>Domains</strong><br>Data Science, AI/ML, Data Analytics, Software Engineering, ML Engineer</td>
    <td align="center"><strong>Region</strong><br>🇺🇸 USA</td>
    <td align="center"><strong>Next job fetch in</strong><br>03 hours: 00 minutes</td>
    <td align="center"><strong>Experience</strong><br>0-2 years</td>
  </tr>
</table>
<!-- METRICS:END -->

<p align="center">
  <a href="https://venkatsubash2003.github.io/Jobs4Me_Live/"><strong>Open the live jobs website</strong></a>
</p>

---

## Live Board Rules

| Signal | What this repo does |
| --- | --- |
| Role fit | Keeps AI/ML, data science, analytics, data engineering, software, platform, cloud, web, mobile, and closely related engineering roles. |
| Posting date | Keeps jobs posted on or after June 19, 2026. Jobs with unknown or unparseable posting dates are ignored. |
| Experience | Keeps 0-2 year roles. Jobs with no explicit years are shown as `Not specified`; roles asking for more than 2 years are removed. |
| Location | Keeps U.S. roles only, including U.S.-remote roles. |
| Security clearance | Removes postings that require clearance, public trust, polygraph, or U.S. citizenship-only eligibility. |
| H-1B signal | Shows `✅ Yes` when the company appears in prior H-1B sponsor records; otherwise shows `❌ No`. This is informational only. |
| Resume alignment | Converts resume keyword matches into a 0-100% alignment score for each role. |

## Dashboard Layout

Jobs are grouped into separate tables by posting date. The newest dates appear first. Inside each date table, H-1B sponsor matches are listed first, then roles with the strongest resume alignment percentage.

## Data Sources

This scraper pulls from ATS boards configured in `data/ats_boards.yml` plus the larger imported inventory in `data/companies.json`. Supported systems include Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Workable, Pinpoint, Breezy, and Avature. It also searches Workable's global jobs API for relevant U.S. roles.

## Automation

GitHub Actions runs `.github/workflows/update-jobs.yml` every 3 hours using the cron schedule `0 */3 * * *` in UTC. When fresh matches change, the workflow commits the updated `README.md`, `docs/index.html`, and `docs/jobs.json` back to this repository. The website is deployed from `docs/` by `.github/workflows/deploy-site.yml`.

## Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m jobs4me.update_readme
```

## Configuration

| Variable | Purpose |
| --- | --- |
| `FETCH_WORKERS` | Concurrent workers for non-Workday ATS boards, default `24`. |
| `WORKDAY_FETCH_WORKERS` | Concurrent workers for Workday boards, default `2` to reduce `429` rate limits. |
| `WORKDAY_BOARD_LIMIT` | Optional cap for Workday boards during debugging or constrained runs. Leave unset to attempt all imported Workday boards. |
| `H1B_SPONSORS_CSV_URL` | Optional CSV URL or local path with employer names from historical H-1B records. |

To use the PDF resume parser, place your resume at `resume/resume.pdf`. The workflow installs `pypdf`, so PDF parsing is available in GitHub Actions.

## Latest Matches

<!-- JOBS:START -->
_Last updated: 2026-12-19 21:00 UTC_

**Showing 1576 roles across 164 posting dates.** H-1B sponsor matches: **101**.

### 2027-02-27 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Engineer III | Deloitte | Dallas, Texas, United States | 2 | ❌ No | 19% | <a href="https://apply.deloitte.com/en_US/careers/JobDetail/Data-Engineer-III/379057"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2027-02-26 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Project - Software Engineer III | Deloitte | Detroit, Michigan, United States | 2 | ❌ No | 11% | <a href="https://apply.deloitte.com/en_US/careers/JobDetail/Project-Software-Engineer-III/378916"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-19 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Physical Systems & AI Spring Intern (Austin) | Exowatt | Austin, TX | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/exowatt/dd76f84c-43c2-457b-b0ed-71ca14481d3e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-18 · 29 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer - MTS | Salesforce | California - San Francisco; California - Palo Alto; Washington - Bellevue | 2 | ✅ Yes | 33% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/External_Career_Site/job/California---San-Francisco/Machine-Learning-Engineer---MTS_JR368439"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Intern | Element Biosciences | San Diego - Headquarters | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/elementbiosciences/jobs/6293625004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II - Full Stack | Deloitte | Multiple Locations | 2 | ❌ No | 33% | <a href="https://apply.deloitte.com/en_US/careers/JobDetail/Software-Engineer-II-Full-Stack/379041"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Product Engineering - Discovery & Recommendations | Twitch | San Francisco, CA | 1 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8993679002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer – Identity & Access Management | Lambda | Bellevue Office | 2 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/Lambda/9f67b0c1-e5ff-4478-943a-f9d640bd0e1a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Engineering Intern (Summer '27) | Kira | New York | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/kira/d2bdaa5d-e8b1-4605-b23c-e34019611e5e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Applied AI, Rotational Program | Anthropic | San Francisco, CA | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5446014008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer | Voyager Technologies | Pittsburgh, PA; Littleton, CO | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/voyagertechnologiesinc/jobs/4552758009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Application Security | Cloudflare | Hybrid | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8495452?gh_jid=8495452"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Creator Content | Roblox | San Mateo, CA, United States | 2 | ❌ No | 22% | <a href="https://careers.roblox.com/jobs/8475761?gh_jid=8475761"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| DevOps Engineer | Clockwork Systems | On Site, Palo Alto, California | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/clockworksystems/jobs/6299524004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Graduate Software Engineer, Open Source and Linux, Canonical Ubuntu | Canonical | Home based - Worldwide | 0-2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/canonical/jobs/8456286"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | 7-Eleven | SSC Irving TX | Not specified | ❌ No | 19% | <a href="https://my7elevenhr.wd12.myworkdayjobs.com/en-US/Careers/job/SSC-Irving-TX/Software-Engineer-Intern_R26_6029-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | Copart | Dallas, TX - Headquarters | Not specified | ❌ No | 19% | <a href="https://copart.wd12.myworkdayjobs.com/en-US/copart/job/Dallas-TX---Headquarters/Software-Engineer-Intern_JR113397"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, GTM | Creatify | San Carlos, CA | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/embedding-vc/868b2cb4-ff65-440a-98c1-d97888018990"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Accelerator Software Engineer, Diagnostics and Debug | Etched.ai | San Jose | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/Etched/b03b607d-88ef-4871-8496-98cfee9cef4b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analog Design Engineer, AI for Chip Design | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/d40e865d-d400-4ff6-a0d1-4b621689723a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Growth Analytics Intern, Applied AI | Pika | Palo Alto HQ | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/pika/07a2b29b-2b3e-49ab-8faf-83a63b796153"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Cloud Infrastructure — Platform Foundations | Block | New York, NY, United States of America | Not specified | ❌ No | 15% | <a href="http://block.xyz/careers/jobs/5516018008?gh_jid=5516018008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Cloud Infrastructure — Platform Foundations | Block | Bay Area, CA, United States of America | Not specified | ❌ No | 15% | <a href="http://block.xyz/careers/jobs/5514415008?gh_jid=5514415008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Business Intelligence Analyst | Two Circles | New York, New York, United States | 1 | ❌ No | 11% | <a href="https://apply.workable.com/j/9FA4FB569F"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Engineer (Backend Leaning) - Payments Engineering | ElevenLabs | Remote | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/ElevenLabs/e4e0450f-d139-4f8e-b210-2f326a680d90"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Engineer (Backend Leaning) - Platform Engineering | ElevenLabs | Remote | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/ElevenLabs/ce3d5a59-fb8c-482b-bc3f-60e44576c5e0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Falcon) | SpaceX | Hawthorne, CA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8991867002?gh_jid=8991867002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Platform | Benchling | San Francisco, CA | 1 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/benchling/d82e6d15-38c5-401c-b5fb-62eee2567005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer | Uster | Knoxville, Tennessee, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/4xDqxkHeRmK7h8ycNbmiDJ/embedded-software-engineer-in-knoxville-at-uster"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Creative Technologist (AI Design Engineer) | Creatify | San Carlos, CA | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/embedding-vc/19ad5a6d-0f9f-4294-bb0c-d6d338eb1c37"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Manufacturing Systems Engineer | Continental | Mount Vernon, IL, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/Continental/744000167948164"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Manufacturing Business Technology Solutions | AbbVie | Tempe, AZ, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/AbbVie/3743990017525706"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-17 · 21 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Intern, Edge AI | Planet | San Francisco, CA | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/planetlabs/jobs/8458821"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Early Career) | Gauntlet | New York City / San Francisco / Los Angeles / Remote | 2 | ❌ No | 33% | <a href="https://jobs.lever.co/gauntlet/2e8b0930-3890-444d-8bce-ff30228f9565"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, Geometric Software Engineer | Planet | San Francisco, CA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/planetlabs/jobs/8458485"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Client Platform Engineer | Gusto | Denver, CO - Hybrid | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/gusto/jobs/8193619"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Clinical AI Researcher | New Lantern | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/newlantern/9bbd0ff7-02af-4165-bed9-13aa01656ec4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Consultant, Data Analytics | Beghou Consulting | Rockville | 2 | ❌ No | 19% | <a href="https://jobs.lever.co/beghouconsulting/fd135d5c-fe80-475d-940f-d2a2443073f5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Scientific Discovery | The Allen Institute for AI | Seattle, WA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/thealleninstitute/jobs/8464865"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Alarm.com | Needham, Massachusetts | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/alarmcom/jobs/8980964002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | PAR Tech | Remote United States | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/PAR%20Technology/5019267a-84cf-4cea-9878-1057ec2b3a71"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Starburst | Boston, MA | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/starburst/jobs/5513586008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | Alarm.com | Needham, Massachusetts | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/alarmcom/jobs/8965468002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | Handshake | San Francisco, CA | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/handshake/6741d7db-47e5-4ccf-835c-0abb2d03d774"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| DevOps Engineer / Platform Engineer - KLPTK | Valsoft Corporation | Beirut, Lebanon | Not specified | ❌ No | 15% | <a href="https://apply.workable.com/j/9A343148CE"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Software Engineer | Sportradar | Mostar, , Bosnia and Herzegowina | 0-2 | ❌ No | 15% | <a href="https://jobs.smartrecruiters.com/sportradar/744000167658809"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Development Engineer II | Expedia Group | Washington - Seattle Campus | 2 | ❌ No | 15% | <a href="https://expedia.wd108.myworkdayjobs.com/en-US/private/job/Washington---Seattle-Campus/Software-Development-Engineer-II_R-112033"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Development & Integration | Delaware Nation Industries | Dahlgren, Virginia, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/4gnTsb5cWdcZ8jsLYy8jMH/software-engineer---development-%26-integration-in-dahlgren-at-delaware-nation-industries"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI Agents | Gradial | Seattle, WA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/gradial/jobs/4559412009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Software Engineer, Integrations | Chooch | United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/r8wgeAMfVgyiX3WLp3SSgL/remote-backend-software-engineer%2C-integrations-in-united-states-at-chooch"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Creator Monetization | Twitch | San Francisco, CA | 1 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8986120002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| SIGINT Software Engineer/Integrator | Sequoia Strategies & Solutions | ABER PROV GRD, Maryland, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/7Rfofp27XbBr5aakuLh2Qi/sigint-software-engineer%2Fintegrator-in-aber-prov-grd-at-sequoia-strategies-%26-solutions"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded System/Software Engineer | Prosync | Miami, Florida, United States | Not specified | ❌ No | 4% | <a href="https://jobs.workable.com/view/63FUtcuc34Bd4A7t8hg9hM/embedded-system%2Fsoftware-engineer-in-miami-at-prosync"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-16 · 15 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer Intern | Copart | Dallas, TX - Headquarters | Not specified | ❌ No | 70% | <a href="https://copart.wd12.myworkdayjobs.com/en-US/copart/job/Dallas-TX---Headquarters/AI-Engineer-Intern_JR113247"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI & ML Engineer | neurohire.ai | United States | Not specified | ❌ No | 52% | <a href="https://jobs.workable.com/view/2ugMqEp94JhbsZ3yKquArN/remote-ai-%26-ml-engineer-in-united-states-at-neurohire.ai"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, Machine Learning & AI | Planet | San Francisco, CA | Not specified | ❌ No | 52% | <a href="https://job-boards.greenhouse.io/planetlabs/jobs/8458657"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer New Grad, Machine Learning Platform - Quora (Remote) | Quora | Remote - Multiple Locations | 0-2 | ❌ No | 41% | <a href="https://jobs.ashbyhq.com/quora/cf34f80e-fe5c-454d-bc9a-4c59993ffda0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Engineer Intern | Collaborative Robotics | Santa Clara | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/cobot/4ebb8088-8efe-4944-b8fd-08747ef7db27"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science PhD Intern | Instacart | United States - Remote | Not specified | ❌ No | 26% | <a href="https://instacart.careers/job/?gh_jid=8488275"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Software Engineer Intern - Connected Warfare | Anduril | Washington, District of Columbia, United States | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5275839007?gh_jid=5275839007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Life Sciences (Infectious Disease) | Anthropic | San Francisco, CA \| New York City, NY | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5512426008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Marketing Systems Engineer | SpaceX | Bellevue, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8989089002?gh_jid=8989089002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Marketing Systems Engineer | SpaceX | Austin, TX | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8989086002?gh_jid=8989086002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Marketing Systems Engineer | SpaceX | New York City, NY | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8989085002?gh_jid=8989085002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Marketing Systems Engineer | SpaceX | San Francisco, CA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8983531002?gh_jid=8983531002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Policy Development, Technical AI Governance | Anthropic | New York City, NY; San Francisco, CA; Washington, DC | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5499863008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Bioinformatics Intern - Spatial Transcriptomics & LLM-based Spatial-Analysis (PhD) | AbbVie | South San Francisco, CA, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/AbbVie/3743990017473736"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Power Systems Engineer II | Relativity Space | Cape Canaveral, Florida, United States | 2 | ❌ No | 4% | <a href="https://boards.greenhouse.io/relativity/jobs/8987510002?gh_jid=8987510002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-15 · 30 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Fuel Pricing Data Scientist Intern | 7-Eleven | SSC Irving TX | Not specified | ❌ No | 41% | <a href="https://my7elevenhr.wd12.myworkdayjobs.com/en-US/Careers/job/SSC-Irving-TX/Fuel-Pricing-Data-Scientist-Intern_R26_6022"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Machine Learning Engineer, Early Career | Roblox | San Mateo, CA, United States | 0-2 | ❌ No | 37% | <a href="https://careers.roblox.com/jobs/8486186?gh_jid=8486186"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, PhD Intern | Instacart | United States - Remote | Not specified | ❌ No | 33% | <a href="https://instacart.careers/job/?gh_jid=8487902"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning PhD Intern, Economics | Instacart | United States - Remote | Not specified | ❌ No | 33% | <a href="https://instacart.careers/job/?gh_jid=8487972"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployed Engineer, Applied AI | Sparksoft | Remote/Hybrid if local to Maryland | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/sparksoftcorporation/jobs/5326415007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Impiricus | Atlanta, GA, New York, NY, or Remote, USA | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/impiricus/jobs/5511994008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer (CI/CD) | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8987261002?gh_jid=8987261002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Nichd Data Scientist | Axle | Bethesda, MD | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/axle/jobs/5323298007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Frontend Software Engineer, Early Career | Roblox | San Mateo, CA, United States | 0-2 | ❌ No | 22% | <a href="https://careers.roblox.com/jobs/8430269?gh_jid=8430269"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Intern | Empire State Realty Trust | New York, New York, United States | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/esrtreit/86ac6ccc-33d8-4130-8cf2-969a9a78c18d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Legal AI Extern, Spring 2027 | Rubrik | Remote or Hybrid (Palo Alto, New York) | Not specified | ❌ No | 22% | <a href="https://www.rubrik.com/company/careers/departments/job.8473767?gh_jid=8473767"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Platform Engineer (Internship) | Woven | Palo Alto, CA | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/woven-by-toyota/bdfc9bba-b623-4c73-a45e-88341a15bc4c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| ML Engineer, II - Tracking | Torc Robotics | Ann Arbor, MI ; Dallas, TX ; Blacksburg, VA | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/torcrobotics/jobs/8985461002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Backend | Robinhood | Menlo Park, CA; New York, NY | 2 | ❌ No | 22% | <a href="https://boards.greenhouse.io/robinhood/jobs/8477890?t=gh_src=&amp;gh_jid=8477890"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, II - Tracking | Torc Robotics | Ann Arbor, MI ; Blacksburg, VA ; Dallas Fort Worth, TX | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/torcrobotics/jobs/8985463002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Developer - VCTS | Valsoft Corporation | Beirut, Lebanon | Not specified | ❌ No | 19% | <a href="https://apply.workable.com/j/DD069DF709"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer Intern | Silna Health | NYC | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/silnahealth.com/46da25e7-e7c7-48e2-9973-4df9fe1bcd5f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied ML/CS PhD Internship (3-6 months) | Cartesian | Cambridge, MA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/cartesiansystems/jobs/4525981009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist III | Expedia Group | Washington - Seattle Campus | Not specified | ❌ No | 19% | <a href="https://expedia.wd108.myworkdayjobs.com/en-US/private/job/Washington---Seattle-Campus/Applied-Scientist-III_R-111292"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Mid. Software Engineer | SBT Global | Plano, TX, United States | Not specified | ❌ No | 19% | <a href="https://jobs.smartrecruiters.com/SBTGlobalInc/3743990017469111"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Development Engineer II | Expedia Group | Washington - Seattle Campus | 2 | ❌ No | 19% | <a href="https://expedia.wd108.myworkdayjobs.com/en-US/search/job/Washington---Seattle-Campus/Software-Development-Engineer-II_R-111927"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Youth Well-Being | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/f4e8a433-ae96-44ac-a7f9-97070335395f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Security Software Engineer, Early Career | Roblox | San Mateo, CA, United States | 0-2 | ❌ No | 15% | <a href="https://careers.roblox.com/jobs/8431693?gh_jid=8431693"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer 2, Atlas Growth Partner Integrations | MongoDB | New York City | 1 | ❌ No | 15% | <a href="https://www.mongodb.com/careers/job/?gh_jid=8383896"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Infrastructure & Distributed Systems | DatologyAI | San Mateo HQ | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/DatologyAI/7a64144a-c612-4af8-bdf8-cdfff03240cc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer, Datacenter Networking | Etched.ai | San Jose | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/Etched/b3df12eb-21b0-4111-8c2b-983747fed89e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Engine Software Engineer, Early Career | Roblox | San Mateo, CA, United States | 0-2 | ❌ No | 11% | <a href="https://careers.roblox.com/jobs/8435831?gh_jid=8435831"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Counsel, Privacy & AI | Hims and Hers | US - Remote | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/hims-and-hers/c14858d4-844b-4cff-9456-9efe6da35e46"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 1776 - Software Engineer | Sigma Defense | Fairmont, West Virginia, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/vxn1dqyhfnHQgvrFJfLniA/1776---software-engineer-in-fairmont-at-sigma-defense"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (req-333) | CATHEXIS | Tysons, Virginia, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/53ub5V4Vr7QGdFz23nPcsq/hybrid-software-engineer-(req-333)-in-tysons-at-cathexis"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-14 · 32 roles · 3 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer – Forward Deployed Engineering (AI FDE) | Databricks | United States | Not specified | ✅ Yes | 41% | <a href="https://databricks.com/company/careers/open-positions/job?gh_jid=8410762002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027 Intern - AI Builder | Salesforce | New York - New York | Not specified | ✅ Yes | 15% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Futureforce_Internships/job/New-York---New-York/Summer-2027-Intern---AI-Builder_JR372300"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer - Sovereign AI Platform | Palantir | New York, NY | 2 | ✅ Yes | 11% | <a href="https://jobs.lever.co/palantir/8ed92b23-7e85-4659-84fb-87229d35632c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist (Search & Rankings) | Farfetch | Porto | Not specified | ❌ No | 67% | <a href="https://jobs.lever.co/farfetch/25d7c961-d965-46c4-b4a6-51a9d373eda6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Robinhood | New York, NY | Not specified | ❌ No | 30% | <a href="https://boards.greenhouse.io/robinhood/jobs/8477099?t=gh_src=&amp;gh_jid=8477099"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Platform | Gridware | San Francisco, CA | 2 | ❌ No | 30% | <a href="https://jobs.lever.co/gridware/60d4ea34-08c4-43ef-8101-40137f2dc6e2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist Product, Corporate Strategy | Robinhood | Menlo Park, CA | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/robinhood/jobs/8477149?t=gh_src=&amp;gh_jid=8477149"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Robinhood | Menlo Park, CA | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/robinhood/jobs/8477136?t=gh_src=&amp;gh_jid=8477136"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Robinhood | New York, NY | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/robinhood/jobs/8477126?t=gh_src=&amp;gh_jid=8477126"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Flight Analysis Software Engineer | Rocket Lab USA | Auckland, NZ | 1 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/rocketlab/jobs/8234904003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Robinhood | Menlo Park, CA | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/robinhood/jobs/8477132?t=gh_src=&amp;gh_jid=8477132"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Wireless Software Engineer Intern - Summer 2027 | Skydio | San Mateo, California, United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/skydio/2282be30-b1b5-41d5-b0b3-d72215338639"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer, People Innovation Labs | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/6fd4c9f4-2599-4017-aed6-de901c9b1a62"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer | Mesh | New York | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/mesh/jobs/5509946008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Site Reliability Engineer - Incident Management/Resiliency (Hybrid) | Enova | Chicago, IL | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/enova/jobs/8485348"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer – Data Intelligence (Sunnyvale, CA) | Applied Intuition | Sunnyvale | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/applied/3ae58e77-49f7-4aef-b703-2bb5bda27b04"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Safety AI | Samsara | Remote - DC; Remote - NYC; Remote - SF Bay Area; Remote - US | Not specified | ❌ No | 15% | <a href="https://www.samsara.com/company/careers/roles/8430056?gh_jid=8430056"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Founding Engineer, AI | Kingdom | Brooklyn, NY | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/Kingdom/dd7599cb-4e64-4bdf-97da-f7e9cb1f875e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, iOS | Mirage | Union Square, New York City | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/mirage/ae1d4c72-7e9a-491b-bc8b-babffe19f48a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Model Serving Platform (Performance) | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/afbb911e-31db-4cfc-959a-87bbe8912f09"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer II, Process Automation | Ultima Genomics | Fremont, California, United States | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/ultimagenomics/jobs/6290987004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Developer | City of Philadelphia | Philadelphia, PA, United States | Not specified | ❌ No | 11% | <a href="https://jobs.smartrecruiters.com/CityofPhiladelphia/744000167018654"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AWS Data Engineer (DOL) | Horizon Industries | REMOTE | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/horizonindustrieslimited/jobs/5510507008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Compute Team) | Infleqtion | Louisville, Colorado, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/sLP7CehEZPuTJj68MSJ1Jp/hybrid-software-engineer-(compute-team)-in-louisville-at-infleqtion"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Compute Team) | Infleqtion | Chicago, Illinois, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/kHACSJkmiyCpZGqjCEP3Lp/hybrid-software-engineer-(compute-team)-in-chicago-at-infleqtion"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Business Intelligence Developer (DOL) | Horizon Industries | REMOTE | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/horizonindustrieslimited/jobs/5510448008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Warehouse Developer | City of Philadelphia | Philadelphia, PA, United States | Not specified | ❌ No | 7% | <a href="https://jobs.smartrecruiters.com/CityofPhiladelphia/744000167020759"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Enterprise Data Warehouse Engineer (DOL) | Horizon Industries | REMOTE | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/horizonindustrieslimited/jobs/5510518008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Development Engineer II - Marketplace Technology | Expedia Group | Washington - Seattle Campus | 2 | ❌ No | 7% | <a href="https://expedia.wd108.myworkdayjobs.com/en-US/search/job/Washington---Seattle-Campus/Software-Development-Engineer-II---Marketplace-Technology_R-111891"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Full Stack) | Mate. | United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/ivmd4SjSVm8TBt7QA62eAR/remote-software-engineer-(full-stack)-in-united-states-at-mate."><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (req-332) | CATHEXIS | Tysons, Virginia, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/fawvf3GoCm7NFwfNBnL1F1/hybrid-software-engineer-(req-332)-in-tysons-at-cathexis"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend, Billing | Ramp | New York, NY (HQ) | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ramp/8fda0ec7-e19f-4407-94b8-e1d2cfabdff1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-12 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer - Agentic AI | DiDi Global | San Jose, CA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/didi/jobs/8477977"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Algorithms & Infrastructure | Base Power | Austin, TX | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/base-power/0ccc74f5-3330-4379-9faa-6ca1b39d4593"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-11 · 18 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer 5 (MLX, Agentic AI, Gen AI platform Services) | Capital One | San Jose CA | Not specified | ✅ Yes | 11% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Jose-CA/AI-Engineer-5--MLX--Agentic-AI--Gen-AI-platform-Services-_R1007499-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer 4 (Gen AI Platform Services: Agentic Systems) | Capital One | San Francisco CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Francisco--CA/AI-Engineer-4--Gen-AI-Platform-Services--Agentic-Systems-_R1004590-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| ML PhD Intern - LLMs & Generative AI | Truveta | Seattle, WA | 1 | ❌ No | 44% | <a href="https://job-boards.greenhouse.io/truveta/jobs/6290567004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, Software Engineer - Enterprise AI | Planet | San Francisco, CA | 2 | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/planetlabs/jobs/8448489"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | Vapi | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/vapi/1bbff9a1-31a0-49cf-b65a-12dd6158f7c1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Consultant | Deloitte | Multiple Locations | Not specified | ❌ No | 26% | <a href="https://apply.deloitte.com/en_US/careers/JobDetail/Software-Engineer-II-Consultant/378182"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Data Scientist - PhD Early Career - Economy | Roblox | San Mateo, CA, United States | 0-2 | ❌ No | 22% | <a href="https://careers.roblox.com/jobs/8379556?gh_jid=8379556"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Avionics Test Software Engineer | VAST | Long Beach, California, United States | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/vast/jobs/4735675006?gh_jid=4735675006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Developer Relations, SI Integrations) | Bandwidth | Raleigh, NC | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/bandwidth/jobs/8448193"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Product (New Grad) | Netic | San Francisco | 0-2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/netic/6186933a-249f-4700-a690-ebc621a24baf"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Workplace Systems | OpenAI | Mountain View | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/5b9d3824-12a3-4574-9d85-932b690ad43f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI / ML (Computer Vision) Engineer | Ignite IT | Ashburn, Virginia, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/rwGPSp7binaBPhH9EonfgE/hybrid-ai-%2F-ml-(computer-vision)-engineer-in-ashburn-at-ignite-it"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern - Software Engineer, Agent Platform | Rescale | Remote (United States) | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/rescale/e8cc3cce-efc0-4d25-82a1-da198842248f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist - Springtail | Astera | Emeryville HQ | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/astera/340bb2b8-4e9f-4587-9f2e-ce914b112ea8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - 304212 | Delaware Nation Industries | Rome, New York, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/aCy9NwNHxAhWTiYn8cq6Dn/software-engineer---304212-in-rome-at-delaware-nation-industries"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Human-Centered AI Research Intern, Human Computer Interaction | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tri/84e8a9b2-9835-4e89-ab1a-f7915341237e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Associate, AI and Cities Lab, Division of Research and Faculty Development | Harvard University | Boston, MA, United States | Not specified | ❌ No | 7% | <a href="https://jobs.smartrecruiters.com/HarvardUniversity/3743990017399269"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Systems Engineer | LV8D Solutions | Chantilly, Virginia, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/eFhdbepAEauFPa2yC3EACT/software-systems-engineer-in-chantilly-at-lv8d-solutions"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-10 · 26 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer 5 (FM Hosting, LLM Inference) | Capital One | San Jose CA | Not specified | ✅ Yes | 11% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Jose-CA/AI-Engineer-5--FM-Hosting--LLM-Inference-_R1007467-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist (All Levels) | FanDuel | Jersey City, New Jersey, United States | 1 | ❌ No | 26% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8471896"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Waymo | PERM - N/A | 1 | ❌ No | 26% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8471762"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Computational Biology | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/d2b97783-e212-4914-beda-5646c14581e1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Computational Chemistry | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/92762061-bc95-4569-b55e-8e019ec09018"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Genomics | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/92427d56-1621-4662-b71e-c1166f51e5ed"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Medicinal Chemistry | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/b8e2e1ba-90b6-4d59-a145-69a3f9f6808a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Microbiology | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/537d8432-d351-4bc8-9243-d9c7a47e707c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Molecular Biology | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/fd8dadd2-64c9-4465-8868-dc32cdc8271d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Protein Design | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/2ff4d4f2-2794-487c-ae9e-2e8119229a99"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences - Small Molecular Design | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/402b4466-0318-4e4e-ae0e-16c12dc4d982"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer 4 | Waymo | PERM - N/A | 2 | ❌ No | 22% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8472166"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Systems Engineer - Software Health and Complexity | Zoox | Foster City, CA | 1 | ❌ No | 22% | <a href="https://jobs.lever.co/zoox/a1ae2adb-7f66-44fd-b72a-08ae1fa2cbe3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer II | Rocket Lab USA | Long Beach, CA | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/rocketlab/jobs/8232182003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science, Omics Intern | Legend Biotech | Somerset, New Jersey, United States | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/legendcareers/jobs/4762567005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, Software Engineer, Knox Security | Samsung Research America | 665 Clyde Avenue, Mountain View, CA, USA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8976875002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Cloud Security | Illumio | Sunnyvale, California - HQ | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/illumio/ba0b72bb-87de-4ef1-9e4d-e5f47ff13e9b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summernaut Program - AI & Management Consulting (Value Engineering) Summer Intern | Celonis | New York, US, New York | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/celonis/jobs/8225282003?gh_jid=8225282003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Translational Data Science Intern | Legend Biotech | Somerset, New Jersey, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/legendcareers/jobs/4762580005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Operations Engineer II, Applied AI (Starlink Regulatory) | SpaceX | Bastrop, TX | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8981935002?gh_jid=8981935002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Operations Engineer II, Applied AI (Starlink Regulatory) | SpaceX | Washington, DC | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8981923002?gh_jid=8981923002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Integrations) | Sumble Inc | United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/8JL1dVhAE2ELt8CWtusooU/remote-software-engineer-(integrations)-in-united-states-at-sumble-inc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, SDK (Language Runtime) | Temporal | United States (Remote) | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/temporal/91660191-6142-4910-82f0-3ec16dc40519"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GTM Systems Engineer | Numeral | San Francisco (HQ) | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/numeral/c99ebb1f-d2de-446b-bda6-eaa991ed877d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Process Data Analyst Intern | Legend Biotech | Somerset, New Jersey, United States | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/legendcareers/jobs/4762662005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - .NET | Experian | Schaumburg, IL, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/Experian/744000166327819"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-09 · 32 roles · 4 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Builder, Emerging Talent | Salesforce | California - San Francisco; Illinois - Chicago; New York - New York | Not specified | ✅ Yes | 19% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Futureforce_NewGradRoles/job/California---San-Francisco/AI-Builder--Emerging-Talent_JR370378"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Senio Software Engineer | Snowflake | US-CA-Menlo Park | Not specified | ✅ Yes | 19% | <a href="https://jobs.ashbyhq.com/snowflake/0feab5e1-6c73-4fe6-818f-22abfc064c14"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer 5 | Capital One | San Jose, CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Jose-CA/Machine-Learning-Engineer-5_R1007039-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Development Engineer | Snowflake | US-WA-Bellevue | 2 | ✅ Yes | 7% | <a href="https://jobs.ashbyhq.com/snowflake/50618cb1-bd34-4b5b-99b1-dd51a4a3c457"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, ML Research Engineer (AI Agent Security) | Samsung Research America | 665 Clyde Avenue, Mountain View, CA, USA | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8971522002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, Wireless Connectivity & AI Incubation Research | Samsung Research America | 6105 Tennyson Pkwy, Suite 300, Plano TX 75024 | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8971836002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI - Summer 2027 Intern | iCapital Network | New York, New York, United States | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/icapitalnetwork/jobs/8958792002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Robinhood | Bellevue, WA | Not specified | ❌ No | 30% | <a href="https://boards.greenhouse.io/robinhood/jobs/8469412?t=gh_src=&amp;gh_jid=8469412"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Credit Cards & Banking Platform | Robinhood | Menlo Park, CA | Not specified | ❌ No | 30% | <a href="https://boards.greenhouse.io/robinhood/jobs/8469448?t=gh_src=&amp;gh_jid=8469448"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Analyst | Brown University Health | Brown University Health | Not specified | ❌ No | 26% | <a href="https://brownhealth.wd12.myworkdayjobs.com/en-US/External_Careers/job/Brown-University-Health/AI-Analyst_JR-117392"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer II | Cohere Health | United States | 2 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/coherehealth/jobs/8225778003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quantitative Analyst | Base Power | Austin, TX | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/base-power/d8f62c73-d754-411e-b30f-99f856659906"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Robinhood | Menlo Park, CA | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/robinhood/jobs/8469399?t=gh_src=&amp;gh_jid=8469399"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Robinhood | Menlo Park, CA | 1 | ❌ No | 26% | <a href="https://boards.greenhouse.io/robinhood/jobs/8469139?t=gh_src=&amp;gh_jid=8469139"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Growth Marketing | Notion | San Francisco, California | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/notion/a44f0b68-2840-4fe6-ab39-72fa3797ece4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineering Intern | Forward Networks | Santa Clara | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/forwardnetworks/jobs/8228732003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist - Revenue Analytics | PrizePicks | Atlanta, GA preferred, Remote; Remote | 2 | ❌ No | 15% | <a href="https://prizepicks.com/position?gh_jid=8226840003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer/Research Scientist-Post Training, Consumer Agents | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/c33a5bc3-208f-4691-9c6d-8c672ea82fc8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Rust) | Sonar | Geneva | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/sonarsource/e2f1d595-8e2d-42a1-9727-80b5fb4f2149"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern, Java – Apps Team | Forward Networks | Santa Clara | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/forwardnetworks/jobs/8228746003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Cloud Security | Illumio | Sunnyvale, California - HQ | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/illumio/f2b92f0a-eb68-49f4-9b90-9980b688b204"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Infrastructure | Base Power | Austin, TX | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/base-power/10772e1c-dfad-4161-9e9e-5f34728c4745"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Wireless Software Engineer | Skydio | San Mateo, California, United States | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/skydio/f1ecf164-714c-4f1a-b672-d763f5724c03"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Founding Software Engineer (Backend) - Intern | Hypercubic | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/hypercubic/3eccd189-8e95-4279-abf5-b790534fca2f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware Systems Engineer, Signal Integrity | Anthropic | San Francisco, CA | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5505954008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Thermal & Fluid Analysis) | SpaceX | Starbase, TX | 1 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8976476002?gh_jid=8976476002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Product - Deployments | Base Power | Austin, TX | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/base-power/71c01bd2-a940-43b1-9522-218204c201be"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, Microcontrollers | Base Power | Austin, TX | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/77b3a098-6728-4e3b-a2ea-a99249e30ef0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, Platform | Base Power | Austin, TX | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/2fd9d020-3f75-4ea1-bdd7-1fb5d7723ebc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Salesforce Platform Engineer | OTR Solutions | Roswell, GA | 0-2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/otrcapital1/jobs/8978284002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend - Core Experience | Base Power | Austin, TX | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/02ca6e34-9827-4183-b05c-b73d06038640"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend - Deployments | Base Power | Austin, TX | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/9ed279a2-a39d-4b75-bbee-bff898b448c3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-08 · 39 roles · 3 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer 4 - Machine Learning Experiences (MLX) | Capital One | San Jose CA | Not specified | ✅ Yes | 11% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Jose-CA/Machine-Learning-Engineer-4---Machine-Learning-Experiences--MLX-_R1004237"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer 4 | Capital One | Plano, TX | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/Plano-TX/Machine-Learning-Engineer-4_R1006322-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer 4 (Risk Tech) | Capital One | McLean VA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/McLean-VA/Machine-Learning-Engineer-4--Risk-Tech-_R1007117"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Production Software Engineer, Radar Systems | Anduril | Fort Collins, Colorado, United States | Not specified | ❌ No | 44% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5320928007?gh_jid=5320928007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, IT AI Engineering, Summer 2027 | Lucid Motors | Newark, CA | Not specified | ❌ No | 37% | <a href="https://lucidmotors.com/careers/search/5290776007?gh_jid=5290776007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, BS/MS, Machine Learning Engineer | Waymo | Mountain View, California | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8464008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, Generative AI Software Engineer | Samsung | San Diego, California, United States (9868 Scranton) | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8227801003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Vehicle Pose Sensor Fusion (Internship) | Woven | Palo Alto, CA | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/woven-by-toyota/11749443-9b77-4ab9-8f88-3a60a73fcbcd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, AI Strategy and Governance, Summer 2027 | Lucid Motors | Newark, CA | Not specified | ❌ No | 26% | <a href="https://lucidmotors.com/careers/search/5290803007?gh_jid=5290803007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analytics Engineer | Coinbase | Remote - USA | 1 | ❌ No | 22% | <a href="https://www.coinbase.com/careers/positions/8447396?gh_jid=8447396"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| DevOps Engineer | Minitab | State College, Pennsylvania, United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/minitab/jobs/8225823003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, AI Strategy and Value Realization, Summer 2027 | Lucid Motors | Newark, CA | Not specified | ❌ No | 22% | <a href="https://lucidmotors.com/careers/search/5290807007?gh_jid=5290807007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist - Mobile Manipulation, Behaviors | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/tri/cd92d274-47d8-45e7-b0ad-d3fc2efa56ba"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | FanDuel | Atlanta, Georgia, United States | Not specified | ❌ No | 22% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8430228"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Deployment Analyst | Silna Health | NYC | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/silnahealth.com/c851be4c-3216-4880-abe9-68da78bbed11"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer I | Thorlabs | Newton, New Jersey, United States | 2 | ❌ No | 19% | <a href="https://apply.workable.com/j/40BC2A67B2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Business Intelligence Developer | Allegiant Air | Las Vegas, NV | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/allegiantair/ac7c3b98-551d-4414-bb61-5a8bc2b5a207"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Analytics | Decagon | San Francisco | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/decagon/da7b2a8d-e090-4ee3-b4fb-359827c6a3ec"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer w/AI Enabled Experience | Insperity | TX Home Office | Not specified | ❌ No | 19% | <a href="https://insperity.wd12.myworkdayjobs.com/en-US/NSP/job/TX-Home-Office/Software-Engineer_JR103344"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 1797 - Systems Engineer | Sigma Defense | Perry, Georgia, United States | 1 | ❌ No | 15% | <a href="https://apply.workable.com/j/9FF576A85E"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Consulting Pre-Sales Systems Engineer, Strategics - Comcast | Pure Storage | Denver, Colorado; New York, New York; Remote, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8430097"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Programmer Analyst - Marketing Analytics (entry-level data scientist) | Datalab USA | Germantown, MD | 0-2 | ❌ No | 15% | <a href="https://jobs.lever.co/datalabusa/bcbca84c-35b2-4d7d-aa9b-e3a0405e8cf3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I (Req 1330) | Pathward | Remote | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/pathward/jobs/6275418004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer | Power Technology | Columbia, Maryland, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/9MFAKT4SPDkmLqyFG88W6n/hybrid-ai-engineer-in-columbia-at-power-technology"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer (1042) - Data Enablement - DataSF, Office of City Administrator | City and County of San Francisco | San Francisco, CA, United States | Not specified | ❌ No | 11% | <a href="https://jobs.smartrecruiters.com/CityAndCountyOfSanFrancisco1/3743990017326045"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware Systems Engineer, Thermal | Anthropic | San Francisco, CA | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5505796008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Prism) | Northwood Space | Torrance, CA | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/northwoodspace/3322d72a-45a2-4e93-81f6-edc07132130c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I | Horace Mann | Remote | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/horacemannservicecorporation/jobs/6278465004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 1710 - Software Engineer II | Sigma Defense | Huntsville, Alabama, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/34DP7TbPG8k164qzmqhqwL/1710---software-engineer-ii-in-huntsville-at-sigma-defense"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 1792 - Software Engineer | Sigma Defense | Norfolk, Virginia, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/nmaiecFZM4bYdECktiqvJH/hybrid-1792---software-engineer-in-norfolk-at-sigma-defense"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 1798 - 390 Software Application Developer | Sigma Defense | Dahlgren, Virginia, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/eEUf89B4Ey9T4Y128E7WbY/1798---390-software-application-developer-in-dahlgren-at-sigma-defense"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 - AI and People Transformation Intern, NYC | MongoDB | New York City | Not specified | ❌ No | 7% | <a href="https://www.mongodb.com/careers/job/?gh_jid=8462940"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Associate - Data Science and AI for Leaders, Division of Research and Faculty Development | Harvard University | Boston, MA, United States | Not specified | ❌ No | 7% | <a href="https://jobs.smartrecruiters.com/HarvardUniversity/3743990017316684"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Language Evaluators - Arabic (Jordan) | RWS | Amman | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/88d250dd-cc9d-4ff7-b147-ab6849b95d00"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Language Evaluators - Arabic (Morocco) | RWS | Casablanca | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/bd59fe02-f340-4af3-89cb-11253d0cf223"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Language Evaluators - French (Morocco) | RWS | Casablanca | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/f19de6d0-4a3c-44e0-b4db-19300ade0bc9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Language Evaluators - Spanish (Dominican Republic) | RWS | Santo Domingo | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/9fe3f92e-a36f-4a29-a946-dbaaab407ede"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded System/Software Engineer | Prosync | Baltimore, Maryland, United States | Not specified | ❌ No | 4% | <a href="https://jobs.workable.com/view/vZ8zVbEEZavktTruV5TBoy/embedded-system%2Fsoftware-engineer-in-baltimore-at-prosync"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer I | Relativity Space | Stennis Space Center, Mississippi, United States | Not specified | ❌ No | 4% | <a href="https://boards.greenhouse.io/relativity/jobs/8975125002?gh_jid=8975125002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-07 · 24 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer 5 (AI Foundations) | Capital One | New York NY | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/New-York-NY/AI-Engineer-5--AI-Foundations-_R1007059"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer 5 (AI Foundations, Agentic Systems and Personalization) | Capital One | New York NY | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/New-York-NY/AI-Engineer-5--AI-Foundations--Agentic-Systems-and-Personalization-_R1007158-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | Orchard | San Francisco | 2 | ❌ No | 41% | <a href="https://jobs.ashbyhq.com/orchard/58cc4c3f-3ef2-4fe3-a81f-160916e67aaa"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | OptiTrack | Corvallis, Oregon, United States | 2 | ❌ No | 41% | <a href="https://apply.workable.com/j/15E18D1357"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, MS/PhD, Waymo Planner Technology - Machine Learning Engineer | Waymo | Mountain View, California | Not specified | ❌ No | 37% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8458009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer (Components - Software Tools) | SpaceX | Hawthorne, CA | 2 | ❌ No | 33% | <a href="https://boards.greenhouse.io/spacex/jobs/8974631002?gh_jid=8974631002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer | Solace Health | United States | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/Solace/c1dbfca6-6b0e-47a5-a161-2412af9cdaf3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Tamarind Bio | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/tamarindbio/6ceb7764-ddac-476f-8135-9175041dba5e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | OptiTrack | Corvallis, Oregon, United States | 2 | ❌ No | 26% | <a href="https://jobs.workable.com/view/5JdFH1yiFJiUjb7qyTmiqe/hybrid-machine-learning-engineer-in-corvallis-at-optitrack"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data & Analytics Engineer | HomeVision | United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/homevision/471bb81c-e1dd-4367-ac68-5708afd39200"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist Intern — Foundation Models, World Models, and Closed-Loop RL | XPENG Motors | Santa Clara, CA | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/xpengmotors/jobs/8975276002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern, AI Enablement (USA) | Pinterest | San Francisco, CA, US; Seattle, WA, US | Not specified | ❌ No | 19% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8443043"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Computer Vision Engineer | Ignite IT | Ashburn, Virginia, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/kjeBwyGmNWBNfLLpwZ1E6c/hybrid-ai%2Fml-computer-vision-engineer-in-ashburn-at-ignite-it"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Research Scientist | Cartesian | Cambridge, MA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/cartesiansystems/jobs/4538947009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist (15.52) | OCT Consulting, LLC | Washington, District of Columbia, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/ngVPfpCHghFykeMgGgn6um/remote-data-scientist-(15.52)-in-washington-at-oct-consulting%2C-llc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| FIRMWARE UPDATE SOFTWARE ENGINEER - CONTRACT | Rocky Talkie | San Francisco, California, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/qp5Pxd3QA3KDRUxbuy8jv3/hybrid-firmware-update-software-engineer---contract-in-san-francisco-at-rocky-talkie"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Hyperscale CI and Testfleet Support | Pure Storage | Santa Clara, California | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8442717"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend - Distributed Compute | Base Power | Austin, TX | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/base-power/5ea771cb-099f-40e7-a73f-a813494dc037"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Infrastructure Security | Notion | San Francisco, California | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/notion/6cc63b00-3a79-4f34-ae85-7b7283ecbf1d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Project & Data Analyst (1822), GovOps Contracting & Procurement Reform Team, Office of the City Administrator | City and County of San Francisco | San Francisco, CA, United States | 2 | ❌ No | 7% | <a href="https://jobs.smartrecruiters.com/CityAndCountyOfSanFrancisco1/3743990017296126"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality Systems Engineer | SpaceX | Woodinville, WA | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8973368002?gh_jid=8973368002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Development Engineer II, Infrastructure | CLEAR | New York, New York, United States | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/clear/jobs/8381598"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Computer Vision Engineering Intern | Intuitive Surgical | Sunnyvale, CA, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/Intuitive/744000165830379"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Development Engineer | Third Wave Systems | Eden Prairie, Minnesota, United States | Not specified | ❌ No | 4% | <a href="https://jobs.workable.com/view/paij6DBF1tK6TQjodEfcPs/software-development-engineer-in-eden-prairie-at-third-wave-systems"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-06 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Developer - TTMS | Valsoft Corporation | Beirut, Beirut Governorate, Lebanon | Not specified | ❌ No | 30% | <a href="https://apply.workable.com/j/35D50C2141"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quantitative Analyst Intern (Digital Assets Market Making - HFT) - Brussels | Keyrock | Brussels | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/Keyrock/2665c2ed-9131-46d9-9a05-564e7a719d33"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-05 · 3 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Distinguished Engineer - AI | Capital One | Bangalore, In | Not specified | ✅ Yes | 4% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/Bangalore-In/Distinguished-Engineer---AI_R1006954-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | Seven Research | New York | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/sevenresearch/jobs/5503414008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer - Summer Intern | Seven Research | New York | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/sevenresearch/jobs/5503416008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-04 · 20 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer 5 (FM Hosting, LLM inference) | Capital One | New York NY | Not specified | ✅ Yes | 11% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/New-York-NY/AI-Engineer-5--FM-Hosting--LLM-inference-_R1007022-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Frontend Engineer, Payments & Risk | Stripe | N/A | 2 | ✅ Yes | 11% | <a href="https://stripe.com/jobs/search?gh_jid=8289422"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, World Model (Evaluations & Safety) | Institute of Foundation Models | Sunnyvale, CA | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/ifm-us/aeccf81c-6995-40b4-8e8d-8a8589590dd7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, World Model (Training) | Institute of Foundation Models | Sunnyvale, CA | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/ifm-us/e0e848cc-ec0b-40e4-83ed-4523dfa6e932"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Experimentation Partnerships | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/d3a2e1c6-05b1-4fb7-a644-8f77067a3f2b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Enterprise Apps | Rubrik | Bangalore | 2 | ❌ No | 22% | <a href="https://www.rubrik.com/company/careers/departments/job.8405589?gh_jid=8405589"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Backend | Affirm | Remote US | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8222697003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Engineer II, Image Build & Release | Horizon3.ai | US, Remote | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/horizon3ai/1ef345da-358f-44fd-af01-88ef76a4e6da"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Site Reliability Engineer (Silicon Engineering) | SpaceX | Redmond, WA | 2 | ❌ No | 19% | <a href="https://boards.greenhouse.io/spacex/jobs/8973113002?gh_jid=8973113002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Ads | Twitch | San Francisco, CA | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8971865002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Gap Year | Netic | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/netic/4d3b7dba-bfca-45f1-867b-0b1a14e805a9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Identity | Hadrian | Los Angeles, CA | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/hadrian-automation/e2f4b767-6e66-43fc-98bb-e2ebab6e5b9a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern - Software Engineer, AI | Rescale | Remote (United States) | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/rescale/bd05ed91-5452-4e83-8698-f1445aa50912"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Safety Data Flywheel | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/cc51d660-e03a-498f-bd45-44525ba3dffa"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Ground Systems Engineer II - Fluids | Rocket Lab USA | Wallops Island, VA | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/rocketlab/jobs/8225808003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Ground Systems Engineer II - Structures & Mechanisms | Rocket Lab USA | Wallops Island, VA | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/rocketlab/jobs/8225810003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware Design Engineer, AI for Chip Design | OpenAI | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/openai/5d258f2f-6031-477d-b49c-aabd9e4ca443"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer - Fleet Infrastructure | Baseten | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/baseten/3911c239-deab-42e3-b435-eb983ffa11b4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern - Agentic AI Solutions | Rescale | Remote (United States) | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/rescale/c89075b5-eee3-4fbd-b104-ac25ae26e4d3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Network (C++) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8967464002?gh_jid=8967464002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-03 · 25 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Deployment Strategist | Snowflake | US-CA-Menlo Park | Not specified | ✅ Yes | 4% | <a href="https://jobs.ashbyhq.com/snowflake/1ffb26ad-9459-4eef-bf85-944abe55ee77"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate AI Solution Consultant | Celonis | Raleigh, US, North Carolina | 1 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/celonis/jobs/7885877003?gh_jid=7885877003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist, Life Sciences | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/a984559b-a1b7-49d3-9610-8f9b84fac656"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer / Research Scientist, Life Sciences | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/445b8437-ce19-4344-8cd8-fafab39dda80"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern, Summer 2027 | GoFundMe | San Francisco, CA | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/gofundme/jobs/8380406"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist/Machine Learning Engineer (req-328) | CATHEXIS | Redwood City, California, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/dU2Sw45oz2YSjJewfZGRXY/data-scientist%2Fmachine-learning-engineer-(req-328)-in-redwood-city-at-cathexis"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Inference Services - Multicloud | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/1fcff8ac-eb85-47f9-9206-62937dcb1f3b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform DevOps Engineer II | Vail Systems | Greater Chicago Area | 2 | ❌ No | 15% | <a href="https://jobs.lever.co/vailsys/460773b4-37d4-45cd-98e5-8706c5fb9216"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I | Relativity Space | Long Beach, California, United States | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/relativity/jobs/8969954002?gh_jid=8969954002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Software Developer (req-329) | CATHEXIS | Redwood City, California, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/nLUspLv65BabcyXvEpMbeo/ai%2Fml-software-developer-(req-329)-in-redwood-city-at-cathexis"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Software Engineer, Signals | Reddit | Remote - United States | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/reddit/jobs/8415139"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Workday Integrations | Insperity | TX Home Office | Not specified | ❌ No | 11% | <a href="https://insperity.wd12.myworkdayjobs.com/en-US/NSP/job/TX-Home-Office/Software-Engineer--Workday_JR103574"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Developer | Accenture | Washington, DC | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/accenturefederalservices/jobs/4733724006?gh_jid=4733724006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Core Experience | Base Power | Austin, TX | 2 | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/f7f3523e-70c0-4c4f-bf5d-6f8e39f68d1a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Growth | Base Power | Austin, TX | 2 | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/ab473247-85f9-4be7-8cd8-da909e7cc9ef"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics Software Engineer | Monarch Quantum | San Diego, California, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/kcjpMbFFexG75YcNkojpWn/robotics-software-engineer-in-san-diego-at-monarch-quantum"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Scientific AI Engineer | Harvard University | Boston, MA, United States | Not specified | ❌ No | 7% | <a href="https://jobs.smartrecruiters.com/HarvardUniversity/3743990017237646"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starlink Aviation) | SpaceX | Redmond, WA | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8968043002?gh_jid=8968043002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starlink Community) | SpaceX | Redmond, WA | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8968047002?gh_jid=8968047002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starlink Enterprise Products) | SpaceX | Redmond, WA | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8968037002?gh_jid=8968037002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starlink High-Throughput Networking) | SpaceX | Redmond, WA | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8968048002?gh_jid=8968048002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starlink Transit) | SpaceX | Redmond, WA | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8968045002?gh_jid=8968045002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Core Experience | Base Power | Austin, TX | 2 | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/8526b173-27e7-4dac-a96f-c71214906758"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Growth | Base Power | Austin, TX | 2 | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/base-power/3bc0ab1f-fac8-4390-9c89-471c942725c3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cloud Engineer | Farfetch | Porto | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/farfetch/d358101f-5db7-4fdf-b9ac-742c9ea51fef"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-02 · 27 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied Researcher 4 (AI Foundations, LLM Core and Agentic AI) | Capital One | San Jose CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Jose-CA/Applied-Researcher-4--AI-Foundations--LLM-Core-and-Agentic-AI-_R1006871"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Researcher 5 (AI Foundations, LLM Core and Agentic AI) | Capital One | San Jose CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Jose-CA/Applied-Researcher-5--AI-Foundations--LLM-Core-and-Agentic-AI-_R1006783-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer Intern, Summer 2027 | GoFundMe | San Francisco, CA | Not specified | ❌ No | 52% | <a href="https://job-boards.greenhouse.io/gofundme/jobs/8438752"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist (Entry Level) - LLMs for Fraud Detection | DataVisor | Mountain View, California, United States | 0-2 | ❌ No | 44% | <a href="https://apply.workable.com/j/26662D53C4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Fraud Analytics | DataVisor | Mountain View, California, United States | 1 | ❌ No | 41% | <a href="https://apply.workable.com/j/FC5ABB4A50"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, AI Wireless Research | Samsung Research America | Berkeley Heights, New Jersey, United States | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8969975002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Data Engineering | Rocket Lab USA | Auckland, NZ | 2 | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/rocketlab/jobs/8218206003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist (Entry Level) - LLMs for Fraud Detection | DataVisor | Mountain View, California, United States | 0-2 | ❌ No | 33% | <a href="https://jobs.workable.com/view/wEGo1wBTbdswk3aUdsz23m/hybrid-data-scientist-(entry-level)---llms-for-fraud-detection-in-mountain-view-at-datavisor"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Fraud Analytics | DataVisor | Mountain View, California, United States | Not specified | ❌ No | 26% | <a href="https://jobs.workable.com/view/bFXmb176VoDHZwksE4PQvz/hybrid-data-scientist%2C-fraud-analytics-in-mountain-view-at-datavisor"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI-Native | Libra Solutions | Nashville, Tennessee, United States | Not specified | ❌ No | 22% | <a href="https://jobs.workable.com/view/nmwgHnabgY9cGctwoGnAF4/remote-software-engineer%2C-ai-native-in-nashville-at-libra-solutions"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI-Native | Libra Solutions | Rosemont, Illinois, United States | Not specified | ❌ No | 22% | <a href="https://jobs.workable.com/view/2RxrAWSUZCc1ADv31N8PYz/remote-software-engineer%2C-ai-native-in-rosemont-at-libra-solutions"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Modeling and Simulation | Kairos Power | Alameda, CA or Remote | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/kairospower/jobs/6240950004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Money Team | Rescale | Remote (North America) | 2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/rescale/13c6317e-4b89-4b34-8f0f-4473db854bc6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Workload Validation | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/e9cf36bb-7663-4dd7-a3a4-f18628bb4703"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Frontend Software Engineer, Dots | OpenAI | New York City | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/3b34eb10-25b0-4a97-bd6d-05fc90ad4981"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform Automation and Infrastructure Engineer | Kairos Power | Alameda, CA or Remote | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/kairospower/jobs/6240939004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Developer Infrastructure | Robinhood | Menlo Park, CA | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/robinhood/jobs/8329091?t=gh_src=&amp;gh_jid=8329091"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GNC Software Engineer (Starship) | SpaceX | Starbase, TX | 1 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8967666002?gh_jid=8967666002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, AI Storage Systems Engineering | Samsung | San Jose, California, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Ads Serving | SpaceX | Palo Alto, CA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8967956002?gh_jid=8967956002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Automation Engineer | OpenSesame | Remote | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/opensesame/jobs/8435659?gh_jid=8435659"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer, Internal Automation | OpenSesame | Remote | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/opensesame/jobs/8435728?gh_jid=8435728"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Business Intelligence Analyst | Sportradar | Gibraltar, , Gibraltar | Not specified | ❌ No | 7% | <a href="https://jobs.smartrecruiters.com/sportradar/744000164731119"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Tutor, Icelandic - Temporary | SpaceX | Remote, United States | Not specified | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8968040002?gh_jid=8968040002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Tutor, Irish - Temporary | SpaceX | Remote, United States | Not specified | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8946177002?gh_jid=8946177002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Tutor, Maltese - Temporary | SpaceX | Remote, United States | Not specified | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8946178002?gh_jid=8946178002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Product Marketing Intern - AI & Automation | Eulerity | New York, NY | Not specified | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/eulerity/jobs/4733509006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-12-01 · 28 roles · 3 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer 5 (Gen AI Platform Services: Agentic AI) | Capital One | San Jose CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Jose-CA/AI-Engineer-5--Gen-AI-Platform-Services--Agentic-AI-_R1003179-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer 5 (Gen AI Platform Services: Agentic AI, Guardrails, Evaluation) | Capital One | San Francisco CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Francisco--CA/AI-Engineer-5--Gen-AI-Platform-Services--Agentic-AI--Guardrails--Evaluation-_R1003168-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer 5 (Gen AI Platform Services: Agentic Systems) | Capital One | New York NY | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/New-York-NY/AI-Engineer-5--Gen-AI-Platform-Services--Agentic-Systems-_R1003178-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science Intern, Masters or PHD Summer 2027 | GoFundMe | San Francisco, CA | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/gofundme/jobs/8380488"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Scenes, Traffic Controls | Waymo | Mountain View, California, United States, San Francisco, California, United States | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8435392"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Safety | SpaceX | Palo Alto, CA | Not specified | ❌ No | 30% | <a href="https://boards.greenhouse.io/spacex/jobs/8966712002?gh_jid=8966712002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Spring 2027: HR Operations & AI Intern | SharkNinja | Needham, MA, United States | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4731594006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027: AI Sharks Applied AI & Analytics Intern (May to August) | SharkNinja | Needham, MA, United States | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4730382006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, AI Algorithm Design for 6G Wireless Communication | Samsung Research America | 6105 Tennyson Pkwy, Suite 300, Plano TX 75024 | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8962812002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer - University Graduate 2027 | Verkada | San Mateo, CA United States | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/verkada/jobs/5298961007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Scientist, Protein Design | Lila Sciences | San Francisco, CA USA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4505107009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Robot Dynamics & Simulation | Toyota Research Institute | Cambridge, MA | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/tri/b5de260e-a136-4b17-9d92-028f08960597"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (2027 Summer U.S.) | Moloco | Menlo Park, California, United States; Seattle, Washington, United States | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/moloco/jobs/8220100003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GTM Systems Engineer | Exa Labs | San Francisco, California | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/exa/36daa8de-b491-4053-ace7-dfda7717fe55"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer Intern (2027 Summer U.S.) | Moloco | Menlo Park, California, United States; Seattle, Washington, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/moloco/jobs/8220103003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Internship — Human AI Systems | Snorkel AI | San Francisco, CA (Hybrid) | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/snorkelai/jobs/6275141004?gh_jid=6275141004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Fullstack (Zero to One Labs) | Affirm | Remote US | 1.5 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8207833003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Infrastructure | SpaceX | Palo Alto, CA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8966709002?gh_jid=8966709002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer | Parallel Web Systems | Palo Alto | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/parallel/31b2eb9b-4213-45f5-8fc4-2b51148460dd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| DevOps Engineer - Infrastructure | Kodiak Robotics | Mountain View, CA | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/kodiak/jobs/4529841009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| IT Security & Infrastructure Engineer | Easy Street Capital | Irvine, California | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/easystreetcap/3397cfa7-9048-4739-97c8-4a4eed24aba8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Wireless Software Engineer (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8966313002?gh_jid=8966313002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Wireless Software Engineer (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8962922002?gh_jid=8962922002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Community Engineer, AI & Developer Experience | Cloudflare | Hybrid | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8406907?gh_jid=8406907"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Flight Software Engineer (Starlink Mobile) | SpaceX | Redmond, WA | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8966270002?gh_jid=8966270002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Pipelines | Supabase | Remote, Global | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/supabase/d0d03493-8266-4cbc-ae78-cef4195e171d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | Alphatec Spine | Carlsbad, California, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/onVRpcP2W7kV9uLTqenCLo/software-engineer-ii-in-carlsbad-at-alphatec-spine"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Internship - Summer 2027 | OpenSesame | Remote | Not specified | ❌ No | 4% | <a href="https://boards.greenhouse.io/opensesame/jobs/8435502?gh_jid=8435502"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-30 · 34 roles · 3 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Fullstack Engineer | Airspace Intelligence | Boston, US | Not specified | ✅ Yes | 22% | <a href="https://jobs.ashbyhq.com/airspace-intelligence.com/77960f3f-d131-40b7-93ba-e50fcc608262"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Current Master's - Data Science Internship - Summer 2027 | Capital One | McLean VA | Not specified | ✅ Yes | 4% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/McLean-VA/Current-Master-s---Data-Science-Internship---Summer-2027_R244285-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Current PhD - Data Science Internship - Summer 2027 | Capital One | McLean VA | Not specified | ✅ Yes | 4% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/McLean-VA/Current-PhD---Data-Science-Internship---Summer-2027_R244287-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Research, Multimodal LLM | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 41% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8418200"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist II - Agentic Experiences | Expedia Group | Washington - Seattle Campus; Austin Domain 11 - HomeAway; USA - California - San Jose | 2 | ❌ No | 33% | <a href="https://expedia.wd108.myworkdayjobs.com/en-US/private/job/Washington---Seattle-Campus/Machine-Learning-Scientist-II---Agentic-Experiences_R-109446-2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Autonomy Software Engineer | Skydio | San Mateo, California, United States | 1 | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/skydio/a48fe41b-030b-4f11-bf25-df7446151854"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| PhD Data Scientist Intern [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/zoox/1e4756a9-74a7-4406-b5d5-6c708db9d92d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Business Systems Engineer Intern - AES | Anduril | Costa Mesa, California, United States | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5275848007?gh_jid=5275848007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Sensor Simulation | Nuro | Mountain View, California (HQ) | Not specified | ❌ No | 26% | <a href="https://nuro.ai/careersitem?gh_jid=8430558"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Ads Product | SpaceX | Palo Alto, CA | 1 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8946067002?gh_jid=8946067002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Intern | Netic | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/netic/4fdf0ad2-7cc7-465d-8045-80adf42e90f1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer (X) | SpaceX | Palo Alto, CA | 2 | ❌ No | 19% | <a href="https://boards.greenhouse.io/spacex/jobs/8946059002?gh_jid=8946059002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded software engineer - Edge & on-board deployment | Verra Space | Los Angeles, California, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/4vsEk17pwKiW91rQCatEub/embedded-software-engineer---edge-%26-on-board-deployment-in-los-angeles-at-verra-space"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded software engineer - Edge & on-board deployment | Verra Space | San Francisco, California, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/dp7RKkGCk4UZkZzxiHnF37/embedded-software-engineer---edge-%26-on-board-deployment-in-san-francisco-at-verra-space"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Revenue Data & Analytics Engineer | Empire State Realty Trust | New York, New York, United States | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/esrtreit/6f175dca-c53d-4b46-8886-372164e56aa1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software engineer - Product industrialisation & deployment | Verra Space | Los Angeles, California, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/cq1kBMwj5vP7CECSvtSuAD/software-engineer---product-industrialisation-%26-deployment-in-los-angeles-at-verra-space"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software engineer - Product industrialisation & deployment | Verra Space | San Francisco, California, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/kUWpMeCinuoRnKYjL5gC2p/software-engineer---product-industrialisation-%26-deployment-in-san-francisco-at-verra-space"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Evaluation Infrastructure | SpaceX | Palo Alto, CA | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/spacex/jobs/8946075002?gh_jid=8946075002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Clinical AI Solutions Specialist | Hippocratic AI | Menlo Park, CA | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/Hippocratic%20AI/52d723e5-6599-493b-8e1f-b023a541a00f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployed Engineer - ML | Modal | Stockholm | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/modal/0d9c249b-f305-4b0e-b325-3242ac7274e7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| R&D Intern – Humanoid Robotics & Physical AI | Sereact | Stuttgart Schockenriedstr. 17 | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/sereact/66e3b240-9f1d-4ab1-8911-297df65cb5b8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Training/Inference (C++) | SpaceX | Seattle, WA | 1 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8955832002?gh_jid=8955832002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Training/Inference (C++) | SpaceX | Palo Alto, CA | 1 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8946228002?gh_jid=8946228002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| LLM Researcher | Jane Street | New York, New York, United States | Not specified | ❌ No | 11% | <a href="https://www.janestreet.com/join-jane-street/apply/8964330002?gh_jid=8964330002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| People Data Analyst | Braze | New York City | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/braze/jobs/8400152"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| People Data Analyst | Braze | Chicago | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/braze/jobs/8400082"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Super Intelligence | SpaceX | Palo Alto, CA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8959567002?gh_jid=8959567002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Kernels/CUDA (C++) | SpaceX | Seattle, WA | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8955830002?gh_jid=8955830002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Kernels/CUDA (C++) | SpaceX | Palo Alto, CA | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8946226002?gh_jid=8946226002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Linux Kernel | SpaceX | Palo Alto, CA | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8966030002?gh_jid=8966030002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Linux Kernel | SpaceX | Seattle, WA | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8946077002?gh_jid=8946077002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Network (C++) | SpaceX | Seattle, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8955825002?gh_jid=8955825002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Network (C++) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8946079002?gh_jid=8946079002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Pega Application Developer | Accenture | Washington, DC | Not specified | ❌ No | 4% | <a href="https://boards.greenhouse.io/accenturefederalservices/jobs/4732874006?gh_jid=4732874006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-29 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| ML engineer - Differentiable physics | Verra Space | Los Angeles, California, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/9TJTkK4w2JKq89ZQDfEfG4/ml-engineer---differentiable-physics-in-los-angeles-at-verra-space"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| ML engineer - Differentiable physics | Verra Space | San Francisco, California, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/bMDNnKWFQY7fDt6mpbEds2/ml-engineer---differentiable-physics-in-san-francisco-at-verra-space"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-27 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Embedded | Apex | Los Angeles | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/apex-technology-inc/3fcb723d-da79-4b36-847b-541d613b19d5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Operating Systems | Apex | Los Angeles | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/apex-technology-inc/4336aa85-3b5b-427c-a46e-611a9010bac3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-26 · 13 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Engineer | Discord | San Francisco Bay Area | 2 | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/discord/jobs/8942144002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| DevOps Engineer | Nium | Malta | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/nium/3a802f58-972f-4b44-855b-3c60841f0947"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Site Reliability Engineer (US - Pacific/mountain time) | PostHog | Remote (US) | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/PostHog/1464036f-94d5-4dbd-aef8-fe99246a26d4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Beam Planning (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8962750002?gh_jid=8962750002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Beam Planning (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8962728002?gh_jid=8962728002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, C++ (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8938572002?gh_jid=8938572002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, C++ (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8938571002?gh_jid=8938571002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, High Performance Computing (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8962753002?gh_jid=8962753002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, High Performance Computing (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8962752002?gh_jid=8962752002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Low Latency Computing (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8962757002?gh_jid=8962757002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Low Latency Computing (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8962756002?gh_jid=8962756002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Starlink Network | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8938574002?gh_jid=8938574002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Starlink Network | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8938556002?gh_jid=8938556002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-25 · 20 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - Computing Platform (New Graduate) | XPENG Motors | Santa Clara, CA | 0-2 | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/xpengmotors/jobs/8962912002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analyst Internship | ConnectPrep | Washington, District of Columbia, United States | Not specified | ❌ No | 22% | <a href="https://apply.workable.com/j/9F465A2E1A"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, LLM Inference Acceleration Architecture (MoE & Attention–FFN Disaggregation) | Samsung | San Jose, California, United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8216717003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | WPP | Copenhagen | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/wpp/jobs/8800433002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Accounts) - Summer 2027 | Bandwidth | Raleigh, NC | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/bandwidth/jobs/8414448"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| ML Scientist, Retrieval & RAG for Scientific Literature | Lila Sciences | Cambridge, MA USA; San Francisco, CA USA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4477299009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Billing) - Summer 2027 | Bandwidth | Raleigh, NC | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/bandwidth/jobs/8414452"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Programmable Voice) - Summer 2027 | Bandwidth | Raleigh, NC | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/bandwidth/jobs/8414426"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Web, Government Products | Robinhood | Menlo Park, CA; New York, NY | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/robinhood/jobs/8355577?t=gh_src=&amp;gh_jid=8355577"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Emergency Services) - Summer 2027 | Bandwidth | Raleigh, NC | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/bandwidth/jobs/8414430"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Trust) - Summer 2027 | Bandwidth | Raleigh, NC | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/bandwidth/jobs/8414436"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Cloud Infrastructure | Render | Remote: United States | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/render/a22230e6-803d-4e2e-82f8-ff5f500cdc3d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Device - Software Engineer (Firmware) | Span | Bengaluru | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/span/49e95a7b-944e-4b4c-8a25-2187c092a75d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Digital Marketing Intern - Technical AI & Automation | Eulerity | New York, NY | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/eulerity/jobs/4732314006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Early Career Software Engineer, Product Engineering | Parallel Web Systems | San Francisco | 0-2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/parallel/8b4ff118-444c-425a-b33b-f38d8338d87c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Flight Software (Starship) | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8963079002?gh_jid=8963079002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Flight Software (Starship) | SpaceX | Hawthorne, CA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8963078002?gh_jid=8963078002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Flight Software (Starship) | SpaceX | Starbase, TX | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8802854002?gh_jid=8802854002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Success Consultant | Podium | Lehi, Utah | 2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/podium81/jobs/8416283"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist — Computational Connectomics | Astera | Emeryville HQ | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/astera/110f9208-6f4e-4b76-a114-c210c75463ac"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-24 · 26 roles · 3 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Strategic Finance Analyst II - AI & Data Systems | Snowflake | US-CA-Menlo Park | 2 | ✅ Yes | 26% | <a href="https://jobs.ashbyhq.com/snowflake/e8b43774-6ade-4c0a-ab68-9d92fc4ace7b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer 4 (Gen AI Platform Services) | Capital One | San Francisco CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Francisco--CA/AI-Engineer-4--Gen-AI-Platform-Services-_R1005389-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer 4 (Gen AI Platform Services) | Capital One | San Francisco CA | Not specified | ✅ Yes | 7% | <a href="https://capitalone.wd12.myworkdayjobs.com/en-US/Capital_One/job/San-Francisco--CA/AI-Engineer-4--Gen-AI-Platform-Services-_R1003498-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer, Mid-Market Enterprise | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/1af2996f-046c-466f-bf35-4b13da116af4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer, Mid-Market Enterprise | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/f568de05-d557-4e70-aa12-256c637c7ef5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI-Based Scale & Performance Test Automation Intern | Illumio | Sunnyvale, California - HQ | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/illumio/78a9e57d-c213-405b-9cf3-6e68109a4ce7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist – Recursive Self-Improvement | Institute of Foundation Models | Sunnyvale, CA | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/ifm-us/7afe03d9-a0ae-4d47-90c6-78faca1d8621"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Big Data Analyst [Finance] | Eulerity | New York, NY | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/eulerity/jobs/4731948006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer in Test | Veeva | California - Pleasanton | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/veeva/48dd28f0-4bb2-4c20-bab5-d5e1ba61ef22"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Test Automation Internship (Summer 2027) | Apex | Los Angeles | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/apex-technology-inc/2268adcb-a0f6-4e12-a206-8f99e048486d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Core Platform (Agent Infra) | Baseten | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/baseten/a3f47901-a5e9-40f8-ae6b-8695f3e3528c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Data Protection | Rubrik | Palo Alto, CA | 2 | ❌ No | 15% | <a href="https://www.rubrik.com/company/careers/departments/job.8314058?gh_jid=8314058"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I | Wurl | Remote - United States | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/wurljobs/jobs/4731759006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend — ChatGPT Voice | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/d22b6934-3bdc-459f-b801-87195d79be8a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Full Stack — ChatGPT Voice | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/0d06daee-298b-4594-a67b-8955d07adb22"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Platform Security (All Levels) | Render | Remote: United States | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/render/566c3a20-bfc3-4ba0-a6f4-d378e05a5525"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Space Foundations — Real-Time Systems | OpenAI | Seattle | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/e1823ba3-a94c-410f-b064-217a1d71c866"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Space Foundations — Search & Databases | OpenAI | Seattle | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/f3f3ba4c-cc37-44fe-a8b1-5aa4553c3092"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware/Production Test Software Engineer | Astranis | San Francisco, CA | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/astranis/jobs/4731856006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Fullstack - Stage Lyon - Theodo | Theodo | Lyon | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/theodo/29015fa4-7c0b-4c5e-b294-5afaaeadc78e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Platform Engineer, Observability | Minerva | New York City | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/minerva/8d819b13-b714-44cf-b4cf-a7d23af76a91"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Site Reliability / Cloud Platform Engineer (Agent Infra) | Baseten | San Francisco | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/baseten/cfc186d9-261a-46c6-87a9-fb001edf57e1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer 1 | Serko Ltd | California City, California, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/vTJBwWgUWVRMoip8Avio3v/hybrid-software-engineer-1-in-california-city-at-serko-ltd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer 1 | Serko Ltd | Washington, Pennsylvania, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/2vqUVCvZEt5bwe5x6ZMPiA/hybrid-software-engineer-1-in-washington-at-serko-ltd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer 1 | Serko Ltd | Seattle, Washington, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/tja2RLmDxi4fs9WjwRwRRa/hybrid-software-engineer-1-in-seattle-at-serko-ltd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer III - Pleasanton, CA | Calyxo | Pleasanton, CA | Not specified | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/calyxo/jobs/5308821007?gh_jid=5308821007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-23 · 12 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer | Airspace Intelligence | Boston, US | Not specified | ✅ Yes | 48% | <a href="https://jobs.ashbyhq.com/airspace-intelligence.com/e73bc055-8563-4199-b895-678ccf6b0372"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Spring/Summer PhD Intern, AI Research | Samsung Research America | 665 Clyde Avenue, Mountain View, CA, USA | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8955762002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer Internship - Data Engineering and Data Science | Capital Technology Group | Hybrid (Silver Spring, MD) | Not specified | ❌ No | 33% | <a href="https://boards.greenhouse.io/capitaltg/jobs/5307074007?gh_jid=5307074007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Spring/Summer Intern, Computer Vision | Samsung Research America | 665 Clyde Avenue, Mountain View, CA, USA | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8955802002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Platform Engineer | Koddi | Fort Worth, Texas | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/koddi/jobs/8944760002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Integration Software Engineer II, Arene Applied Engineering | Woven | Ann Arbor, MI | 2 | ❌ No | 15% | <a href="https://jobs.lever.co/woven-by-toyota/beb88d3e-3f05-4e2d-9718-2a7520cce9a0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Intern (Summer 2027) | Benchling | San Francisco, CA | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/benchling/96370d1b-d35e-446b-8e26-dce088860099"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Success Consultant | Podium | Lehi, Utah | 1 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/podium81/jobs/8411298"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| DevOps Engineer - HFT (USA) | Trexquant | Stamford, Connecticut, United States | 2 | ❌ No | 11% | <a href="https://apply.workable.com/j/4035FBAEA0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend - Device Analytics | Base Power | Austin, TX | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/base-power/578a5f17-ce99-4897-ae6c-9491163e759f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Bioinformatics Software Engineer | Harvard University | Boston, MA, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/HarvardUniversity/3743990017041546"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Part-Time Data Scientist | Harvard University | Boston, MA, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/HarvardUniversity/3743990017041426"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-22 · 6 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer / Research Scientist, Post-Training — Collective Alignment (User Signals) | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/ce15d226-65db-43f1-98ec-078e96a3a281"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer/Research Scientist-Post Training, Proactivity | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/d1906ab2-b829-4a13-b1f2-f4af97d699fa"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer/Research Scientist- Post Training, Model Experience | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/bc85c1a9-0f75-4c3a-807b-6d2bb26c8445"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer / Research Scientist - Post Training, Memory | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/ecfe655c-1369-4bcd-aae0-4a3b75fdf61b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer / Research Scientist, Health | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/6785d983-8831-46d0-9c81-443f83664948"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer / Research Scientist, Human Flourishing | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/740b5d1b-f63d-49bb-962d-8e2778e925ef"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-21 · 9 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer / Research Scientist, Finetuning | Anthropic | San Francisco, CA \| New York City, NY \| Seattle, WA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5489567008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Infrastructure (C++) | Bot Auto | Houston, TX | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/botauto/jobs/5491569008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Creative AI Engineer | Harvey | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/harvey/e46d48b8-57c7-401c-be33-f56774dc072d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Creative AI Engineer | Harvey | New York | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/harvey/a42047fc-fbd1-4e14-bf10-15207ae2d060"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Electrical Systems Engineer (Falcon & Dragon) | SpaceX | Hawthorne, CA | 1 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8957866002?gh_jid=8957866002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer | Waymo | PERM - N/A | 2 | ❌ No | 15% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8407651"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Distributed Systems Engineer - Network Services | Cloudflare | Hybrid | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8401112?gh_jid=8401112"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer - Network Data Plane Software | Cloudflare | Hybrid | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8401119?gh_jid=8401119"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer - Network Software Performance | Cloudflare | Hybrid | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8401122?gh_jid=8401122"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-20 · 12 roles · 3 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI/ML Engineer Intern – Generative AI, PhD – Summer 2027 (Mountain View, CA) | LinkedIn | Mountain View, CA, United States | Not specified | ✅ Yes | 11% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000162623639"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Engineer Intern – Search and Recommender Systems, PhD – Summer 2027 (Mountain View, CA) | LinkedIn | Mountain View, CA, United States | Not specified | ✅ Yes | 7% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000162623368"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Engineer Intern, Master's - Summer 2027 (Mountain View, CA) | LinkedIn | Mountain View, CA, United States | Not specified | ✅ Yes | 7% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000162628808"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, AI/ML, Vehicle Infotainment, Summer 2027 | Lucid Motors | Newark, CA | Not specified | ❌ No | 63% | <a href="https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Intern | OpusClip | Mountain View | Not specified | ❌ No | 33% | <a href="https://jobs.ashbyhq.com/opusclip/1966160d-8b4a-40f8-96c5-39a6d81122c2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Integrity | OpenAI | San Francisco | Not specified | ❌ No | 33% | <a href="https://jobs.ashbyhq.com/openai/f6cada21-0f54-4d8a-884e-e3c64edd4789"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer, Computer Vision | Avride | Austin, Texas | Not specified | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/avride/jobs/4516788009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer 3, Agentic Integrations | MongoDB | United States | Not specified | ❌ No | 15% | <a href="https://www.mongodb.com/careers/job/?gh_jid=8406812"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Observability | The Trade Desk | Sydney | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/thetradedesk/jobs/5302971007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Supply Chain AI Intern [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/zoox/1a41e141-7e0b-4474-b4eb-bf89032bd7a8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Base Labs Research Scientist - RL Environments | Baseten | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/baseten/7dd86198-2132-4620-8c8d-af3dbcdb86e3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Development Test (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8943795002?gh_jid=8943795002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-19 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Space Systems Engineer | Planet | San Francisco, CA | 2 | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/planetlabs/jobs/8302165"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, Software Engineer, SDET, Summer 2027 | Lucid Motors | Newark, CA | Not specified | ❌ No | 26% | <a href="https://lucidmotors.com/careers/search/5290911007?gh_jid=5290911007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Research Scientist, Open-Endedness | Lila Sciences | San Francisco, CA USA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4215959009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer | Netic | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/netic/bb664b2a-d4a2-4c58-99c8-107cddcafde2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Software Engineer, GNC (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 19% | <a href="https://boards.greenhouse.io/spacex/jobs/8753321002?gh_jid=8753321002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cloud DevOps Engineer | Lumafield | San Francisco, CA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/lumafield/22baab6c-e40c-4d26-9172-8f942449a758"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Systems Engineer | Pure Storage | Chicago, Illinois; Lehi, Utah; Raleigh, North Carolina | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8393948"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Operating Systems Engineer \| Consumer Devices | OpenAI | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/openai/efed424b-e025-400f-8ac3-73e962b85751"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Serko Ltd | Seattle, Washington, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/eudoxc4irekwWdSxsVK8bq/hybrid-software-engineer-in-seattle-at-serko-ltd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Collections Infra | Notion | San Francisco, California | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/notion/0fb1f7e2-ffe4-433c-a27d-62fa7f1d880f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Process Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | 1 | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8954083002?gh_jid=8954083002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-18 · 20 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| ML Ops Engineer | Sony Interactive Entertainment | United States, San Diego, CA | Not specified | ❌ No | 41% | <a href="https://job-boards.greenhouse.io/sonyinteractiveentertainmentglobal/jobs/6240810004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Entry Level) | Kira | New York or San Francisco | 2 | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/kira/d92f1ac9-1abb-448c-b039-22643d9bb8a7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Business Systems Engineer Intern | Anduril | Costa Mesa, California, United States | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5300647007?gh_jid=5300647007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Applied Research PhD Intern, Summer 2027 | Crusoe | San Francisco, CA - US | 2 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/Crusoe/8d1d162e-7bed-44fb-aff8-6af75b62937b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Design Software (Starship) | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8950626002?gh_jid=8950626002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Design Software (Starship) | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8949395002?gh_jid=8949395002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer | Zscaler | Zagreb, HRV | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/zscaler/jobs/5297273007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, Architecture Research Engineer (Agentic AI Workload Characterization) | Samsung | San Jose, California, United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Machine Learning | Ema | Mountain View (Hybrid) | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/ema/9728a171-9617-4533-9f03-10c14c3b6ca5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Software Engineer, Device Foundation Models | Falcomm | Atlanta, Georgia, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/92WNLpb8siHj9dWKMbuQvS/ai%2Fml-software-engineer%2C-device-foundation-models-in-atlanta-at-falcomm"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Software Engineer, EM and Physics Surrogates | Falcomm | Atlanta, Georgia, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/4tZ9c7Mk1D4gCZBnQC9SwW/ai%2Fml-software-engineer%2C-em-and-physics-surrogates-in-atlanta-at-falcomm"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Contract Student Worker - Data Scientist (20 hrs wk) | Zoox | Foster City, CA | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/zoox/c6d372ce-1203-4d34-bd3e-f637e7d23483"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Data Scientist | Integra FEC | Austin, Texas | 0-2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/integra/jobs/5487065008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Enterprise Apps | Hadrian | Los Angeles, CA | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/hadrian-automation/11e18ee0-243b-46a8-a9e5-fd67095e3a15"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Commerce | Twitch | Seattle, WA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8949388002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agent Identity | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/a9a5a979-06a5-49af-95f3-7c537e3105c0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer, Data Loss Prevention | Cloudflare | Hybrid | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8386246?gh_jid=8386246"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Software Engineer, Full Stack Product | Falcomm | Atlanta, Georgia, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/11rSbdv3fAUcyqtmw2WRa6/ai-software-engineer%2C-full-stack-product-in-atlanta-at-falcomm"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Site Reliability Engineer Intern-Afton, Texas | Galaxy | Afton, Texas | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/galaxydigitalservices/jobs/6265138004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Data Specialist - Luxembourgish | RWS | Brussels | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/rws/02b5cd1e-7f5b-4120-8abf-eb7a93ea7033"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-17 · 14 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| 2027 Machine Learning Engineer Intern | Anduril | Santa Ana, California, United States | Not specified | ❌ No | 44% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5274037007?gh_jid=5274037007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Software Engineer Graduate Intern - AI/CAD Integration | Falcomm | Atlanta, Georgia, United States | 0-2 | ❌ No | 41% | <a href="https://apply.workable.com/j/41F139E6F7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML Software Engineer Undergraduate Intern - AI/CAD Integration | Falcomm | Atlanta, Georgia, United States | Not specified | ❌ No | 41% | <a href="https://apply.workable.com/j/64D0E86EFE"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starship) | SpaceX | Bastrop, TX | 2 | ❌ No | 37% | <a href="https://boards.greenhouse.io/spacex/jobs/8949363002?gh_jid=8949363002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| JAVA Software Engineer, Flights | KAYAK | Kaunas Office | 2 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/kayak/8ee20bcc-9bce-4392-99da-ebe82ccf0a83"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist/Machine Learning Engineer (req-326) | CATHEXIS | Tysons, Virginia, United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/tWmtqcPsvoz8sv8tLaFntu/data-scientist%2Fmachine-learning-engineer-(req-326)-in-tysons-at-cathexis"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Dots for Companies | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/7447dd43-9bf5-445f-bb8c-ba57756c8d04"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics & Physical AI Spring Intern (Miami) | Exowatt | Miami, FL | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/exowatt/ec23e694-6716-450d-bfbb-276ca8da3d1c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Site Reliability Engineer | mthree | Alpharetta, Georgia, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/mthreerecruitingportal/jobs/4730263006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Rubrik | bangalore | Not specified | ❌ No | 15% | <a href="https://www.rubrik.com/company/careers/departments/job.8349847?gh_jid=8349847"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I (Factory Platform) | Relativity Space | Long Beach, California, United States | 1 | ❌ No | 11% | <a href="https://boards.greenhouse.io/relativity/jobs/8949325002?gh_jid=8949325002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Engineer - ElevenMusic | ElevenLabs | Remote | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ElevenLabs/0547cf3a-856f-4db2-8307-73db634c4096"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Column | San Francisco, CA | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/column/8ad3cf7b-7ea3-47f6-86c4-c83a9d78ff50"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend, AI Ventures | Ramp | New York, NY (HQ) | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ramp/3cfbf693-58e3-423f-87a8-a93dbd0839b0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-16 · 5 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| ML Infra Engineer, Compute | Physical Intelligence | San Francisco | Not specified | ✅ Yes | 19% | <a href="https://jobs.ashbyhq.com/physicalintelligence/e81c8b57-4a6c-4d24-a166-e2c881718fdc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Data Scientist - PhD Early Career - Safety | Roblox | San Mateo, CA, United States | 0-2 | ❌ No | 26% | <a href="https://careers.roblox.com/jobs/8384186?gh_jid=8384186"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend - Government Products | Robinhood | Menlo Park, CA; New York, NY | 2 | ❌ No | 22% | <a href="https://boards.greenhouse.io/robinhood/jobs/8385931?t=gh_src=&amp;gh_jid=8385931"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Engineer - Connectivity | Verkada | San Mateo, CA United States | 1 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/verkada/jobs/5296748007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Wireless Validation (Starlink Mobile) | SpaceX | Palo Alto, CA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8943817002?gh_jid=8943817002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-15 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Product | Netic | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/netic/2ae2cae2-03cb-4bc7-986a-a93de10f46df"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Infrastructure | Netic | San Francisco | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/netic/178a50d3-f3e8-4031-829f-ce6d6f3ed245"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-14 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied Scientist, Product Policy Research & Measurement | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/73875295-889e-4373-b20f-654e85c66ba4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Cloud Platform | Baseten | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/baseten/bbf1b1a9-c90e-438d-8e5c-2bac67cc8df0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, 3D Rendering | Mirage | Union Square, New York City | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/mirage/e1da4a65-5b18-4a9b-873e-5b261a350104"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-13 · 11 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Vulnerability Management | Stripe | na | 2 | ✅ Yes | 15% | <a href="https://stripe.com/jobs/search?gh_jid=8384567"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Frontend Engineer | Airspace Intelligence | Boston, US | Not specified | ✅ Yes | 11% | <a href="https://jobs.ashbyhq.com/airspace-intelligence.com/137579af-c726-4f28-9055-9d2f508e0bd2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, ChatGPT Finances | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/26cfb873-f30a-4a13-b7b6-52833ea48ec9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern, ML Compiler (Kernel Auto-Tuning) | Samsung | San Jose, California, United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8203052003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Contract Student Worker- Software Engineer Mobile Developer Experience | Zoox | Foster City, CA | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/zoox/895ed1fe-9547-40d1-aec5-ffed2a2f82e3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Contract Student Worker - Software Engineer (40hrs/wk) | Zoox | Foster City, CA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/zoox/839d987e-2236-4efe-8753-ee208b8d4e29"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Open Benchmarks Red Team | Snorkel AI | New York City, NY (Hybrid); San Francisco, CA (Hybrid) | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/snorkelai/jobs/6260926004?gh_jid=6260926004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | GovDash | New York | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/govdash/911b41b3-c74a-44db-88ea-96cafb957466"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality Control Specialist for AI/ML with Armenian Language | TSMG | Remote in Armenia | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/c1f751c5-3742-43e7-bc98-8789eba3d640"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Applied AI | Euronet Worldwide, Inc. | Leawood, Kansas, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/k5dw5SmmQEijC3fUjXX6rC/hybrid-software-engineer%2C-applied-ai-in-leawood-at-euronet-worldwide%2C-inc."><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Fullstack, Spend Controls | Ramp | New York, NY (HQ) | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ramp/6e717b06-6613-42ad-a1ee-f852a305fa37"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-12 · 21 roles · 4 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Labs Rotational Fellowship, Emerging Talent | Salesforce | California - San Francisco; Washington - Seattle; New York - New York | 2 | ✅ Yes | 33% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/External_Career_Site/job/California---San-Francisco/AI-Labs-Rotational-Fellowship--Emerging-Talent_JR367643-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Labs Rotational Fellowship, Emerging Talent | Salesforce | California - San Francisco; Washington - Seattle; New York - New York | 2 | ✅ Yes | 33% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Futureforce_NewGradRoles/job/California---San-Francisco/AI-Labs-Rotational-Fellowship--Emerging-Talent_JR367643"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Identity & Access Management | Snowflake | US-WA-Bellevue | Not specified | ✅ Yes | 11% | <a href="https://jobs.ashbyhq.com/snowflake/d699971b-0c25-48e4-8733-7e8bd2328536"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Systems and Infrastructure | LinkedIn | Mountain View, CA, United States | Not specified | ✅ Yes | 4% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000161375119"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer | InMobi | San Mateo, CA | 2 | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/inmobi/jobs/8113314"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer | Empire State Realty Trust | New York, New York, United States | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/esrtreit/9ec61f1b-1eeb-44c8-8be2-f25167b83267"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist Intern [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/zoox/0f42ac76-3821-4805-8b59-446477d1e1db"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer \| Robotics | Gecko Robotics | Pittsburgh | 2 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/gecko-robotics/e36468fe-2e54-4269-ad7e-c772fa9fa3a0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Clinical Research Scientist | Omada Health | Remote, USA | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/omadahealth/jobs/8346685"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data & AI Platform, Intern - Summer 2027 | Lightmatter | Boston, MA | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/lightmatter/jobs/5474807008?gh_jid=5474807008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027: Data Science Intern (May to August) | SharkNinja | Needham, MA, United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4727539006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer | FanDuel | New York City | 2 | ❌ No | 19% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8357302"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer | Yext | Budapest, Hungary | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/yext/jobs/8282396"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Aerospace Software Engineer (Starfall) | SpaceX | Hawthorne, CA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8939698002?gh_jid=8939698002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Product Engineer | Brain Co. | New York City, NY | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/brainco/f7cdb12f-9224-4e02-bbbd-ca77e054e7d9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Software Engineer | Skyryse | El Segundo, CA | 0-2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/skyryse/jobs/8384242"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer 3, Agentic Integrations | MongoDB | New York City | Not specified | ❌ No | 15% | <a href="https://www.mongodb.com/careers/job/?gh_jid=8348102"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Ads (Backend) | KAYAK | Cambridge Office | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/kayak/85165d45-de15-444d-8a5e-b7fdb8f3cf1e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Expert Data Scientist, AI Fraud Applications | Experian | United States, UNITED STATES, United States | Not specified | ❌ No | 7% | <a href="https://jobs.smartrecruiters.com/Experian/744000161185369"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Mountlake, Terrace, Wa | Mindful Support Services | Mountlake Terrace, Washington, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/dcXEks9cF3kxWBYTRRTYYx/software-engineer---mountlake%2C-terrace%2C-wa-in-mountlake-terrace-at-mindful-support-services"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Safety - Abuse and Fraud | Exa Labs | San Francisco, California | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/exa/57a15778-679b-45ef-a6d1-2aa3103b77d9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-11 · 20 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineering Intern (Masters/PhD) - Summer 2027 | Riot Games | Los Angeles, USA | Not specified | ❌ No | 44% | <a href="https://www.riotgames.com/en/work-with-us/job/8356771?gh_jid=8356771"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Automated Driving Advanced Development Intern, Machine Learning Research | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 41% | <a href="https://jobs.lever.co/tri/da4b4832-36e7-4703-9841-c319efd6d495"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer (Starship) | SpaceX | Starbase, TX | 2 | ❌ No | 37% | <a href="https://boards.greenhouse.io/spacex/jobs/8938027002?gh_jid=8938027002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployment AI Engineer III (Embedded Solutions) | Insperity | Kingwood, TX | Not specified | ❌ No | 37% | <a href="https://insperity.wd12.myworkdayjobs.com/en-US/NSP/job/Kingwood-TX/Forward-Deployment-AI-Engineer-III--Embedded-Solutions-_JR103543"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starship) | SpaceX | Hawthorne, CA | 2 | ❌ No | 37% | <a href="https://boards.greenhouse.io/spacex/jobs/8937029002?gh_jid=8937029002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starship) | SpaceX | Starbase, TX | 2 | ❌ No | 37% | <a href="https://boards.greenhouse.io/spacex/jobs/8937000002?gh_jid=8937000002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Future Product Innovation Research Intern, Human-AI Computational Design | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/tri/ad346610-e4a6-4cd2-a357-11d731b136a2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Partner Applied AI Engineer, Google Cloud | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/9a57d693-24ad-4457-a408-50617551ea5e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Partner Applied AI Engineer, Oracle and Cloud ISV | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/edfaa3d2-3434-4e51-af74-3945d63ad871"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform Engineer II | Yes Energy | Bucharest, RO | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/yesenergy/jobs/5479576008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform Engineer III | Yes Energy | Bucharest, RO | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/yesenergy/jobs/5479603008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Python Engineer (AI) - MID Profile - BN 12/11/26 | MARGO | Warsaw | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/margo-group/498b1f04-fdad-438d-abc9-acdef9fcc2da"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| ML Engineer | LiteLLM | San Francisco | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/litellm/ee96c797-fb2b-4f91-9639-6017ae73c34c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Contract Student Worker - Software Engineer (20/hrs week) | Zoox | Foster City, CA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/zoox/116fa648-0397-47b5-a7ab-08d7f96594b3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Commerce | Twitch | San Francisco, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8934067002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied ML Engineer - Model R&D | Nascent | Remote - United States | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/nascent/c9482147-5f04-45c1-85b1-40a2a8e6f0e4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Virtual Platform | Rubrik | Palo Alto, CA | 1 | ❌ No | 11% | <a href="https://www.rubrik.com/company/careers/departments/job.8351288?gh_jid=8351288"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Product Support Specialist - Enterprise | Podium | Lehi, Utah | 2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/podium81/jobs/8380825"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Transformation Intern | Arcesium | New York | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/arcesiumllc/jobs/5257251007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Education Intern | Leland | Leland HQ - Lehi, UT | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/leland/94347c0b-273b-4c17-9987-563912629633"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-10 · 21 roles · 4 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Internship - Connectivity Platform and Product | Palantir | Denver, CO | Not specified | ✅ Yes | 19% | <a href="https://jobs.lever.co/palantir/eb496d6a-a960-43d3-a09b-e3843052f54e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027 Intern - AI Research Incubator | Salesforce | California - Palo Alto; California - San Francisco | Not specified | ✅ Yes | 19% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Salesforce_Research/job/California---Palo-Alto/Summer-2027-Intern---AI-Foundry-Incubation_JR366655-2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027 Intern - AI Research Incubator | Salesforce | California - Palo Alto; California - San Francisco | Not specified | ✅ Yes | 15% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Futureforce_Internships/job/California---Palo-Alto/Summer-2027-Intern---AI-Foundry-Incubation_JR366655-3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Frontend Engineer, Link | Stripe | N/A | 2 | ✅ Yes | 11% | <a href="https://stripe.com/jobs/search?gh_jid=8353949"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | Handshake | San Francisco, CA | Not specified | ❌ No | 52% | <a href="https://jobs.ashbyhq.com/handshake/42aca7f5-2f58-40ef-a6ce-19027d32a12f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineering Intern - Summer 2027 | Addepar | New York, NY | Not specified | ❌ No | 41% | <a href="https://job-boards.greenhouse.io/addepar1/jobs/8927543002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Human-Centered AI Research Intern, Causal Reasoning Models (Summer 2027) | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 37% | <a href="https://jobs.lever.co/tri/be41a03c-460e-4ff7-b817-f012aa1c4b37"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analytics Intern | Arista Networks | Austin, TX, United States | 1 | ❌ No | 26% | <a href="https://jobs.smartrecruiters.com/AristaNetworks/744000160961018"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware In Loop (HIL) Software Engineer Intern - Winter 2027 | Skydio | San Mateo, California, United States | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/skydio/add7fd86-78e6-483e-98cd-cdfc1029fded"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Robot Learning - Continual Adaptation | Toyota Research Institute | Cambridge, MA | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/tri/dbdce3b6-fc88-47d2-a78c-9ec34c66e6d1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Middleware Software Engineer Intern - Summer 2027 | Skydio | San Mateo, California, United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/skydio/c85af510-9fe4-4167-a914-c3ab344bef03"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Simulation & Reinforcement Learning | Bot Auto | Houston, TX | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/botauto/jobs/5478642008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Product Management Intern, Agentic AI | Parspec | Hybrid - San Mateo, California | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/parspec/aa7b7f63-b31f-47fa-a711-b76d93028e56"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Soft Matter Simulations | Lila Sciences | Cambridge, MA USA; San Francisco, CA USA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4465081009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Multi Media LLC | United States | Not specified | ❌ No | 19% | <a href="https://jobs.workable.com/view/fomAmsTZKqLrECgi2haMeT/remote-software-engineer-in-united-states-at-multi-media-llc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Marketing | Kalshi | New York Office | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/kalshi/49734bb7-ca1f-40fe-a5cf-27ccb8f70c6e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Controls | Applied Intuition | Sunnyvale | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/applied/351d255a-42cf-43ec-b2f1-2a15369415d1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summernaut Program - AI & Management Consulting (Value Engineering) Summer Intern | Celonis | Raleigh, US, North Carolina | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/celonis/jobs/8198760003?gh_jid=8198760003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Calibration and Equipment Systems Engineer I | Penumbra Inc | Alameda, CA | 2 | ❌ No | 11% | <a href="https://jobs.lever.co/penumbrainc/5602dc11-6706-465f-9cfd-b97bbcb496e6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Compensation Operations Partner, AI & Automation | Block | Bay Area, CA, United States of America | Not specified | ❌ No | 7% | <a href="http://block.xyz/careers/jobs/5476641008?gh_jid=5476641008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Western Digital | San Jose, CA, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/WesternDigital/744000160973301"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-09 · 16 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Co-op, Software, Applied AI Platform Engineer | Lila Sciences | San Francisco, CA USA | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4472540009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Automated Driving Advanced Development Intern, ML Research | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 33% | <a href="https://jobs.lever.co/tri/9c48b236-e6ad-4b97-9380-c675e5432415"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Contract Data Scientist (40 hrs/wk) | Layer Health | Boston or NYC | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/layerhealth/jobs/5477331008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Internal Platforms | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8934566002?gh_jid=8934566002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Internal Platforms | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8934563002?gh_jid=8934563002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Manufacturing Systems | SpaceX | Bastrop, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8934567002?gh_jid=8934567002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Generalist Software Engineer(s) | Pylon | Menlo Park Office | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/pylon/ec7069c3-be77-4885-aed3-aa64f8f71f39"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Research Scientist | EliseAI | San Francisco | 0-2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/EliseAI/2c7b711e-2fd2-439f-a3da-f9ac435e900a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Electrical Hardware Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8930403002?gh_jid=8930403002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Salesforce Tester | FanDuel | Los Angeles, California, United States | 2 | ❌ No | 11% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8367808"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Salesforce Tester | FanDuel | Atlanta, Georgia, United States | 2 | ❌ No | 11% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8367806"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Salesforce Tester | FanDuel | New York City | 2 | ❌ No | 11% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8334276"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Knowledge Engine – Data Infrastructure | Exa Labs | Zurich | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/exa/aafbd05e-730a-4926-b693-3204c15614cd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Web Infrastructure | Notion | San Francisco, California | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/notion/06c2599d-4dd5-4f97-843f-7194b546f042"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Recruiting Intern - AI & Automation | Eulerity | New York, NY | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/eulerity/jobs/4728431006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist | Harvard University | Cambridge, MA, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/HarvardUniversity/3743990016725996"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-08 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Growth | Garage | New York City | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/garage/5119e260-d0e4-4ad1-b264-1951f7dcc3f8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-07 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineering Intern, Operational Safety [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/zoox/0168ad29-2fd8-4c91-865c-b9fff8aa30c1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-06 · 27 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Backend Engineer, Internationalisation | Stripe | Barcelona | Not specified | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8353516"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, MS/PhD, Machine Learning, Simulation Realism (World Model) | Waymo | Mountain View, California, United States | Not specified | ❌ No | 33% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8358262"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Machine Learning - Generative World Models & Controllable Simulation | Waymo | Mountain View, California, United States | Not specified | ❌ No | 33% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8351210"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science Intern [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 33% | <a href="https://jobs.lever.co/zoox/85c6aec7-8da2-445d-9c4d-812365dbce97"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer Intern | Tinder | Palo Alto, California | Not specified | ❌ No | 33% | <a href="https://jobs.lever.co/matchgroup/860a839a-5be3-44dc-916f-eb2e71d67d72"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Software Engineer, (Forward Deployed), GPS | Scale AI | Kuwait City, Kuwait | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/scaleai/jobs/4751645005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Spring 2027: AI/Sharks Applied AI & Analytics Co-op (January to June) | SharkNinja | Needham, MA, United States | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4725275006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist Intern | Tinder | San Francisco, California | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/matchgroup/573621f6-9931-4e39-840a-1d04171be2ff"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Preparedness | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/bd1ac97f-20f9-4727-9f92-7064035a416f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, BS/MS, Software Engineer, Multiverse | Waymo | San Francisco, California, USA | Not specified | ❌ No | 22% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8350832"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Platform Engineer | GiveCampus | United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/givecampus/jobs/4479171009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer | Scale AI | Kuwait City, Kuwait | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/scaleai/jobs/4751059005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Backend | Affirm | Remote US | 1.5 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8196112003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Intern (PhD) | Duolingo | New York, NY; Pittsburgh, PA | Not specified | ❌ No | 19% | <a href="https://careers.duolingo.com/jobs/8928712002?gh_jid=8928712002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Engineer Intern | Tinder | Palo Alto, California | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/matchgroup/54a814d1-9a73-43d7-a266-c933ffd99ce3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Founding Machine Learning Engineer | Centralize | Remote, SF, NYC | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/Centralize/6118289f-cf97-4124-a952-e01dceb89498"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Scientific Software Engineer – Algorithms | Pendar Technologies | Cambridge, MA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/pendartechnologies/jobs/5475948008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer Intern | Parspec | Hybrid - San Mateo, California | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/parspec/0a897c21-0df7-40ba-85f2-694bf6678504"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, GPU Infrastructure | Cohere | Seattle | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/cohere/735f26a3-9456-49e2-8f84-23804534cfe4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Customer Engineer AI/ Start Up's | Cloudflare | Hybrid | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8350836?gh_jid=8350836"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Engineer | Infisical | United States | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/infisical/a7c8a660-ae2a-467c-91dd-db34cfce29e7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Flight Software (Starship) | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8933873002?gh_jid=8933873002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Sensors and System Software (C++, Linux) | Avride | Austin, Texas | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/avride/jobs/4483495009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Operations - Rokt Residency | Rokt | New York, New York, United States | Not specified | ❌ No | 7% | <a href="https://apply.workable.com/j/6D9BD8CE22"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Danish | RWS | Næstved | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/f2a05c66-b2fd-4d26-ab25-4f651bcdd7dc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Swedish | RWS | Stockholm | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/50373eb2-a64d-4512-be3b-781e57621d32"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Fluid Systems Engineer, Starlink Infrastructure | SpaceX | Bastrop, TX | 2 | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8926072002?gh_jid=8926072002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-05 · 12 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Science Extern | BetterHelp | US - Remote | Not specified | ❌ No | 41% | <a href="https://job-boards.greenhouse.io/betterhelpcom/jobs/5439919008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Medical Imaging | Axle | Remote | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/axle/jobs/5286265007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Robot Learning | Toyota Research Institute | Cambridge, MA | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/tri/6afc7585-a464-4c41-93a2-96d15962f325"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Space Operations Software Engineer | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8931476002?gh_jid=8931476002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer-Integration Specialist | City of Philadelphia | Philadelphia, PA, United States | Not specified | ❌ No | 22% | <a href="https://jobs.smartrecruiters.com/CityofPhiladelphia/744000159941284"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Discovery (Engineering & Applied Sciences) | Anthropic | San Francisco, CA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5468937008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Founding Full Stack Software Engineer, Consulting | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/80c40695-5cd7-4206-96b6-873158a8e696"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agent Platform | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/783704d7-5afa-45aa-899b-1d6799f73004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Engine Harmony | Roblox | San Mateo, CA, United States | 2 | ❌ No | 15% | <a href="https://careers.roblox.com/jobs/8243631?gh_jid=8243631"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Virologist – AI Safety and Evaluations | 10a Labs | Remote | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/10alabs/jobs/4482543009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer (Enterprise Products) | SpaceX | Redmond, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8927289002?gh_jid=8927289002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Security Software Engineer | Tailscale | Remote (United States) | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/tailscale/jobs/4733115005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-04 · 14 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Internship - Connectivity Platform and Product | Palantir | New York, NY | Not specified | ✅ Yes | 19% | <a href="https://jobs.lever.co/palantir/130ee501-bd22-4d44-b651-39581ef97743"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Internship - Data Connectors | Palantir | New York, NY | Not specified | ✅ Yes | 15% | <a href="https://jobs.lever.co/palantir/45e4617d-d658-4b30-8dc9-378ca84a027a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Automated Driving Advanced Development Intern, Machine Learning Research (Explainable AI) | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/tri/e7cc38d2-2b08-4349-b322-4d56cac9fb1b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Analytics Enablement | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/5ceff3dd-3503-4ea0-9ade-eeb36b29f14e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Human-Centered AI Research Intern, Human Language Models | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/tri/d4184c04-b963-489a-9a0b-91bc57d6267e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Platform | Everlaw | Oakland, California, United States | 2 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/everlaw/jobs/4726848006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Accounting Analytics & BI Engineer | Anthropic | San Francisco, CA \| New York City, NY | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5471539008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quantitative Software Engineer | FanDuel | Jersey City, New Jersey, United States | Not specified | ❌ No | 22% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8348296"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer \| Infrastructure | Gecko Robotics | New York City | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/gecko-robotics/4f0d1bca-72e2-4d51-81c1-b6a67a8fcad9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware Systems Engineer, AI Hardware | Cloudflare | Hybrid | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8325834?gh_jid=8325834"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Operations Data Analyst II (Contractor) | Latitude AI | Pittsburgh, PA | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/latitude/jobs/8347686"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware Systems Engineer, Hardware Tools / Firmware | Cloudflare | Hybrid | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8306486?gh_jid=8306486"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Applied AI | Deepgram | San Francisco, CA | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/Deepgram/3c9a9729-7ff1-49e3-a388-f108745e4b41"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Freelance Reporter/Analyst – Cybersecurity and AI Law Report and Anti-Corruption Report | ION Group | Remote US | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/ion/541086b5-9de1-4f65-8038-f9690100b442"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-03 · 16 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Full Stack (Data & Video Analysis) | SpaceX | Hawthorne, CA | 2 | ❌ No | 41% | <a href="https://boards.greenhouse.io/spacex/jobs/8927919002?gh_jid=8927919002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer Intern, AI & Robotics | RoboForce | Milpitas, CA | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/roboforce/jobs/5470001008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| EDA Cloud & Developer Infrastructure Engineer | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/4f2d9849-ad00-48d5-a22f-0cb943723999"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Compiler Engineer | Jane Street | New York, New York, United States | Not specified | ❌ No | 26% | <a href="https://www.janestreet.com/join-jane-street/apply/8922042002?gh_jid=8922042002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Manufacturing | SpaceX | Bastrop, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8928919002?gh_jid=8928919002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployed AI Engineer | Promise | San Francisco | 2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/Promise/ac4259d7-1276-440f-b918-851ef3e0faa5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, Generative AI based Imaging and Video R&D | Samsung Research America | 6105 Tennyson Pkwy, Suite 300, Plano TX 75024 | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/samsungresearchamericainternship/jobs/8927216002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Fellow | Axios | Washington, D.C. | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/axios/jobs/8318514"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend/AI Engineer | Reducto | San Francisco Office | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/reducto/66e1299c-aaa9-4bee-b326-26afbd8b86ea"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Documentation Platform Engineer | Tailscale | Remote (United States) | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/tailscale/jobs/4750594005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Pure Storage | Santa Clara, California | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8350702"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Full Stack | Pendo | Raleigh, NC | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/pendo/jobs/8678619002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Insurance Process Specialist | Silna Health | Remote | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/silnahealth.com/9d79f715-6333-4d0c-8c20-2bcaf64fa36a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Security Engineer | Alpaca | Remote - Americas | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/alpaca/jobs/6241656004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Buying & Merchandising AI Analyst | Alo Yoga | Beverly Hills, California, United States | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/aloyoga/jobs/6241245004?gh_jid=6241245004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, Satellite Antenna (Starlink) | SpaceX | Redmond, WA | 1 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8925605002?gh_jid=8925605002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-11-02 · 8 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Scientist | Solace Health | United States | Not specified | ❌ No | 44% | <a href="https://jobs.ashbyhq.com/Solace/9dc2497a-d836-4331-9040-3d9108be8563"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer (Starlink) | SpaceX | Redmond, WA | 1 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8920514002?gh_jid=8920514002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Software Engineer - University Graduate 2027 | Verkada | San Mateo, CA United States | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/verkada/jobs/5280545007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Sunnyvale, CA) | Applied Intuition | Sunnyvale | 1 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/applied/48bab48f-c708-40b6-ac2c-36bb704287b3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analyst | Perry Ellis International | Miami, Florida, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/perryellisinternational/jobs/4724029006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Engineer - Ads Engine | ElevenLabs | Remote | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/ElevenLabs/3abf96ca-2937-4290-9d23-5208aece08b2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starlink) | SpaceX | Redmond, WA | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8922361002?gh_jid=8922361002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Workplace AI Intern | Trace3 | Detroit, MI | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/trace3/jobs/8274799?gh_jid=8274799"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-30 · 12 roles · 5 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Labs Summer Internship, Emerging Talent | Salesforce | California - San Francisco; Washington - Seattle | Not specified | ✅ Yes | 33% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/External_Career_Site/job/California---San-Francisco/AI-Labs-Summer-Internship--Emerging-Talent_JR366248"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Labs Summer Internship, Emerging Talent | Salesforce | California - San Francisco; Washington - Seattle | Not specified | ✅ Yes | 33% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Futureforce_Internships/job/California---San-Francisco/AI-Labs-Summer-Internship--Emerging-Talent_JR366248-2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Master's Machine Learning Engineer, Intern | Stripe | San Francisco, New York City, Seattle | Not specified | ✅ Yes | 33% | <a href="https://stripe.com/jobs/search?gh_jid=8333074"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| PhD Machine Learning Engineer, Intern | Stripe | San Francisco, New York City, Seattle | Not specified | ✅ Yes | 33% | <a href="https://stripe.com/jobs/search?gh_jid=8328662"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Trust & Platform Security | Snowflake | US-WA-Bellevue | 2 | ✅ Yes | 22% | <a href="https://jobs.ashbyhq.com/snowflake/2887def2-f6d8-44fb-b6c4-976329de7d5f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| PhD Software Engineer Intern, Autonomy Software [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 33% | <a href="https://jobs.lever.co/zoox/7b20b929-d9a4-4995-a472-16cd4925a877"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Research Scientist | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 26% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8337719"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, C++ | Path Robotics | Columbus, Ohio | 2 | ❌ No | 19% | <a href="https://boards.greenhouse.io/pathrobotics/jobs/8926017002?gh_jid=8926017002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Accelerated Science Intern, Machine Learning/Agentic AI | Toyota Research Institute | Cambridge, MA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/tri/f8c9ed26-4574-4ad2-954b-b7f5ec365495"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern, Software Systems [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/zoox/8b32157b-ab44-4078-85ea-1d8d7b747a20"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027 Business Intelligence Intern | Divergent Technologies | Torrance, California, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/divergent/jobs/5393519008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern, Software Platforms & Product [Summer 2027] | Zoox | Foster City, CA | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/zoox/88f6cb68-1534-44af-80db-10e43c203520"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-29 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Enablement Engineer | Pure Storage | Santa Clara, California | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8331163"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Baseball Enterprise | Major League Baseball | Boulder, Colorado | 2 | ❌ No | 22% | <a href="https://www.mlb.com/careers/jobs/league?gh_jid=8300921"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer- Early Career (Platform) | Northwood Space | Torrance, CA | 2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/northwoodspace/f7b9e8d5-7368-4a54-b445-ff647f12b1b6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Network Infrastructure Engineer, Global Network Infra (WAN) | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/9f7371c4-e306-4a45-a400-aa2843fabd85"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern, Dealer | Talos | New York | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/Talos-Trading/91fd5274-3b6b-43cf-b366-9f6dc2ae5977"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Business Systems Engineer | Notion | San Francisco, California | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/notion/30a5c739-185f-4a55-8a63-85974d687444"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern, RFQ | Talos | New York | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/Talos-Trading/2c833180-484f-4657-80e3-f822cf1a0285"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Security | Exa Labs | San Francisco, California | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/exa/c4081592-fa8c-4fed-9041-70c62feee157"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Engineer - ElevenCreative Enterprise | ElevenLabs | Remote | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ElevenLabs/34dbe44c-9815-40b2-81f4-91c607fd84b2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Knowledge Engine – Query | Exa Labs | Zurich | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/exa/352ee095-81eb-40b8-99e3-7355317aa208"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Web Crawling | Exa Labs | Zurich | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/exa/a755737f-2181-45aa-8f33-f828dd0b0592"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-28 · 9 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, New Grad | Stripe | Bangalore | 0-2 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8130876"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analyst | CharterUP | Atlanta, Georgia | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/charterup/jobs/5466377008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer - Alts & Data Management | Addepar | New York, NY | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/addepar1/jobs/8912699002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | Alarm.com | Tysons, Virginia | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/alarmcom/jobs/8917790002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer, Deployment and Automation | Etched.ai | San Jose | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/Etched/37798f2c-d2d8-4911-bd5a-41b0f6f7c238"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware Systems Engineer | Cloudflare | Hybrid | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8325821?gh_jid=8325821"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Consulting Pre-Sales Systems Engineer, Strategics - NYC | Pure Storage | New York, New York; Newark, New Jersey | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8326085"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Trading Systems Engineer - Global Options | DRW | New York City | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/drweng/jobs/8325351"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Desktop Systems Engineer | DRW | Chicago | 2 | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/drweng/jobs/8329685"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-27 · 17 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Frontend Engineer, UI Platform | Stripe | Barcelona | 2 | ✅ Yes | 11% | <a href="https://stripe.com/jobs/search?gh_jid=8226890"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Driving Foundation Models | 42dot | Sunnyvale, United States | Not specified | ❌ No | 37% | <a href="https://jobs.ashbyhq.com/42dot/65bd0f6e-1e77-438f-9c52-5730922f132a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| All Levels: Frontend Software Engineer | Hadrian | Los Angeles, CA | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/hadrian-automation/af629fd3-1162-4a8c-bab6-0083bd7f20fc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer | Moss | Warsaw | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/moss/a4cd2807-aabc-4dfb-9256-0b3736582efe"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Risk | FanDuel | Jersey City, New Jersey, United States | 1 | ❌ No | 26% | <a href="https://www.fanduel.careers/open-positions?gh_jid=8303304"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Postdoctoral AI Fellow, Post-Training for Materials Discovery | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/tri/70d2acf0-f013-447d-bdaa-26ae1118bc98"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | PAR Tech | Champaign, IL | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/PAR%20Technology/79feb267-7ce4-4d52-ba73-8652c1ed2595"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Co-Op, AI Nucleic Acid Design | Lila Sciences | San Francisco, CA USA | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4465061009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Growth – Partnerships & Customer Experience | Next Insurance | Palo Alto, CA | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/nextinsurance66/jobs/8043100003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Site Reliability Engineer - AI Platform | Verisign | Reston,Virginia,United States | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/verisign/jobs/8010830003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II - CIAM | Affirm | Remote US | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8040751003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Founding Applied AI Engineer | Doss | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/doss/f698df9b-0fe0-49e6-88d1-f936f1aa301f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GTM Data Analyst | Netic | San Francisco | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/netic/21073800-6406-4c1d-ae5a-22b9f41c3a8d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Storage Systems (Agent Infra) | Baseten | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/baseten/ed8ab178-e7a4-4524-8714-7ef55d574c7d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Strada Education Foundation Internship: Clear Outcomes and Data Science Intern | Strada Education Foundation | Washington, DC | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/stradaeducation/d8109e92-5156-48e2-879f-c9ea299e971b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Intern - Systems Engineer - Summer 2027 | Commonwealth Fusion Systems | Devens, MA | 2 | ❌ No | 7% | <a href="https://jobs.lever.co/cfsenergy/32e62a79-eff5-4a58-83fd-51a60eb57707"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Workforce Operations | Assembled | United States | 2 | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/assembledhq/25d50672-8e19-4c6d-b406-4222dea68ff2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-26 · 16 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer - Reinforcement Learning | pony.ai | Fremont, California, United States | Not specified | ❌ No | 30% | <a href="https://apply.workable.com/j/B61A865299"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer, Launch Software | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8915956002?gh_jid=8915956002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Robotics & AI Engineer | Astera | Emeryville HQ | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/astera/961e401e-a633-408c-85d2-af9cdf529d6a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Scientist - Molecular Force Fields | SandboxAQ | United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/sandboxaq/2ecf82f8-6bab-48d5-b34a-e1c745b7fc60"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Founding Software Engineer, Physical Engineering | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/2c646ef9-6f93-4124-9d51-964d2c5aa783"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Life Sciences (Computational Chemistry) | Anthropic | San Francisco, CA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5461863008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Behavior | pony.ai | Fremont, California, United States | Not specified | ❌ No | 19% | <a href="https://apply.workable.com/j/38035832EE"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Decision Making & Path Planning | pony.ai | Fremont, California, United States | Not specified | ❌ No | 19% | <a href="https://apply.workable.com/j/6137A19FBD"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Evaluation | pony.ai | Fremont, California, United States | Not specified | ❌ No | 15% | <a href="https://apply.workable.com/j/95D88E76BE"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I - Engagement Growth | Twitch | San Francisco, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8917377002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer, Mechanical Tooling | Neuralink | Austin, Texas, United States; South San Francisco, California, United States | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/neuralink/jobs/8044955003?gh_jid=8044955003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Security Data Engineer | Anthropic | Remote-Friendly (Travel Required) \| San Francisco, CA | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5462966008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Compute & Isolation (Agent Infra) | Baseten | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/baseten/7c0ba27d-2f09-42f2-9277-1b756076b00b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Networking (Agent Infra) | Baseten | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/baseten/d7e9ee32-dee8-459f-9d8a-538d65df51ae"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Co-Op, Automated Systems Engineer | Lila Sciences | Cambridge, MA USA | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4462594009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Trading Systems Engineer - Global Options | DRW | Chicago | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/drweng/jobs/8314144"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-25 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| PhD Autonomy Engineer Intern - Deep Learning / Computer Vision, 2027 | Skydio | San Mateo, California, United States | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/skydio/f1a72f5b-6157-47c1-8de9-379a32c7419f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-24 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Scientist Fellow — AI/ML | Axle | Bethesda, MD | Not specified | ❌ No | 44% | <a href="https://job-boards.greenhouse.io/axle/jobs/5274576007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, MS/PhD, Machine Learning, Driver Refinement Foundations | Waymo | San Francisco, CA, USA | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8304574"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Bioinformatics / Data Scientist | Axle | Remote | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/axle/jobs/5274568007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist Fellow — Multi-Omics Analysis | Axle | Bethesda, MD | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/axle/jobs/5274583007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science Fellow — Organoid Biochemistry | Axle | Bethesda, MD | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/axle/jobs/5274581007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-23 · 15 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Payments | Stripe | N/A | 2 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8260982"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, MS/PhD, Software Engineer, ML Frameworks and Efficiency | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 33% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8287385"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer | Makai Labs | New York | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/makai-labs/a350e730-8d80-4528-9d41-497acbd01223"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Engineer, Data | Minerva | New York City | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/minerva/d6927c86-f616-427d-9d42-d1fd6c83c223"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer Intern 2027 - Analytics Engineer Intern | ID.me | Mountain View, CA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/idmeuniversityrecruiting/jobs/8041991003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Growth Pricing | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/191e42f8-cd62-4082-8f72-505c26505e67"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Search Software Engineer | Accenture | Washington, DC | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/accenturefederalservices/jobs/4723358006?gh_jid=4723358006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer - Behavior Verification | Waabi | Remote US | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/waabi/5964c6a7-8232-4ee5-b20d-3309ccd67d6f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer, Internal Systems | Minerva | New York City | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/minerva/5edf818e-6dac-4ec4-8cd2-0659259249eb"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Platform Engineer, Ingestion | Minerva | New York City | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/minerva/6ea8cc3e-cafb-4c3d-bcd9-49336b368988"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Ground Systems Engineer II, Mechanical | Rocket Lab USA | Stennis Space Center, MS | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/rocketlab/jobs/8042954003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| IT Systems Engineer | OpenAI | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/openai/b73e46a6-881a-4413-835a-94b9d5f35d2f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer | ALTEN Technology | Newark, New Jersey, United States | 2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/altentechnologyusa/jobs/5273967007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Strategic Account Executive - AI, San Francisco | GitLab | Remote, United States | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/gitlab/jobs/8895523002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Bosnian | RWS | Sarajevo | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/5097e203-0402-4c70-88a5-abe5ff881a23"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-22 · 26 roles · 5 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Optimization Software Engineer (Civil Aviation) | Airspace Intelligence | Boston, US | Not specified | ✅ Yes | 22% | <a href="https://jobs.ashbyhq.com/airspace-intelligence.com/69ec2552-c05d-46ea-a876-e4768d43e95c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployed Software Engineer, Internship - Warp Speed | Palantir | New York, NY | Not specified | ✅ Yes | 19% | <a href="https://jobs.lever.co/palantir/b3d81928-6c26-432f-8a0a-36602c2eefcb"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployed Software Engineer, New Grad - Warp Speed | Palantir | New York, NY | 0-2 | ✅ Yes | 19% | <a href="https://jobs.lever.co/palantir/66b495eb-aaf9-4bf9-a759-41854534add7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GNC Software Engineer (Civil Aviation) | Airspace Intelligence | Boston, US | Not specified | ✅ Yes | 15% | <a href="https://jobs.ashbyhq.com/airspace-intelligence.com/fac87867-517e-4452-9d41-c74c7ccab3e9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Simulation Software Engineer (Civil Aviation) | Airspace Intelligence | Boston, US | Not specified | ✅ Yes | 15% | <a href="https://jobs.ashbyhq.com/airspace-intelligence.com/10ef9eff-876a-4bd8-a5b2-4853a988b0ca"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, AI Foundations - Recipes | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 26% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8306841"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Frontend Software Engineer Intern | Skydio | San Mateo, California, United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/skydio/89bb6fee-3cd2-4e0b-a1c2-c73de8c1f9bd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Identity Infrastructure | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/551b0d0d-46c2-42fb-bb05-46e2fba8d4db"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer in Test | Veeva | North Carolina - Raleigh | 2 | ❌ No | 19% | <a href="https://jobs.lever.co/veeva/fc5343d1-f637-4729-9ecb-aeb963619e01"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer in Test | Veeva | Massachusetts - Boston | 2 | ❌ No | 19% | <a href="https://jobs.lever.co/veeva/0d88dc70-1023-4ee5-a7fe-67eb0b5cb848"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Software Engineer - Rokt Residency | Rokt | New York, New York, United States | 0-2 | ❌ No | 15% | <a href="https://apply.workable.com/j/616F2D0286"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Billing & Internal Tooling | Baseten | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/baseten/34fd4416-49f3-4ef7-b9f8-5883f8d0710c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Partner Platform | Baseten | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/baseten/08bededd-d362-453e-b014-384a2003cbf1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agentic Commerce | Cloudflare | In-Office | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8312256?gh_jid=8312256"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer | ALTEN Technology | Carson, California | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/altentechnologyusa/jobs/5272670007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Product Builder Intern | OpenSesame | Austin, Texas, United States | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/opensesame/jobs/8313424?gh_jid=8313424"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, Laser Mesh Routing (Starlink) | SpaceX | Bellevue, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852118002?gh_jid=8852118002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, Laser Mesh Routing (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852117002?gh_jid=8852117002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, Laser Mesh Routing (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8849599002?gh_jid=8849599002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Knowledge Engine – Query | Exa Labs | San Francisco, California | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/exa/d785f622-9b1c-4e27-9cb6-686546028576"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Linux Kernel (Starlink) | SpaceX | Bellevue, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852121002?gh_jid=8852121002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Linux Kernel (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852119002?gh_jid=8852119002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Linux Kernel (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852114002?gh_jid=8852114002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Supercomputer Network (Starlink) | SpaceX | Bellevue, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852123002?gh_jid=8852123002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Supercomputer Network (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852122002?gh_jid=8852122002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Supercomputer Network (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8852113002?gh_jid=8852113002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-21 · 25 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Engineer (Starlink Mobile) | SpaceX | Redmond, WA | 1 | ❌ No | 30% | <a href="https://boards.greenhouse.io/spacex/jobs/8694609002?gh_jid=8694609002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Fleet Orchestration Algorithms | Zoox | Foster City, CA | 2 | ❌ No | 19% | <a href="https://jobs.lever.co/zoox/254559af-8372-403b-8220-9b49af400361"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Software Engineer, Experience | Pinecone | New York City | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/pinecone/08760530-e6c3-4167-9272-923d85a2388d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist / Research Engineer - Web Understanding and Structured Retrieval, Search | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/1441816f-6429-426e-8f6d-8e5930a818f9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Turso | Supabase | Remote, Global | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/supabase/7c5eb3fc-1087-4c1c-b3a2-a19fe01dd259"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I - Engagement Growth | Twitch | Seattle, WA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8906750002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analyst I | Thorlabs | Newton, New Jersey, United States | Not specified | ❌ No | 15% | <a href="https://apply.workable.com/j/B3CD05F790"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist / Research Engineer, Safety + Alignment, Search | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/5ef10e09-2b3f-41de-b77c-829787302101"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Scientific Software Engineer – Machine Programming | QuEra Computing | Boston, MA, USA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/queracomputinginc/jobs/5460475008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Privacy Engineering (Lawful Access) | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/e99105f1-0a15-4f25-9538-60312568f835"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Reliability Platform | DoorDash | San Francisco, CA; Sunnyvale, CA; Seattle, WA; New York City, NY | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8304878"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Finance Researcher (MBA Student) | Julius AI | Remote | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/julius/6c6bd21d-b784-4d3a-964f-090c6289bb12"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - 3D Graphics | Mach9 | San Francisco | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/mach9/b5aaabd0-d286-440c-8e95-c650fceb0fa8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend, Accounting | Ramp | New York, NY (HQ) | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ramp/c0a71032-1efb-40dc-b1e8-aa0f30cd5961"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI & Performance Marketing Intern | Dapper Labs | Rotterdam | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/dapper/57fbd995-59d2-4905-a84c-3511e20457fd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Assamese | RWS | Guwahati | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/af968999-dd6a-4133-975d-2921ddc90535"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Catalan | RWS | Barcelona | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/2830ff5e-78f0-4d46-85f3-a1233db1ef6c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Icelandic | RWS | Reykjavik | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/9265f434-013d-4a7c-bf13-6cd2a5722820"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Kyrgyz | RWS | Tashkent | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/0ab32a8b-fd9f-4104-8355-c022a9517481"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Lao (Laos) | RWS | Vientiane | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/50e8adfb-d9f6-4a82-9c9f-6e87b8defb07"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Maltese | RWS | Valletta | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/3a5ae13f-6e6c-4de9-860a-d1333f7ba749"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Recording Contributor - Norwegian Nynorsk | RWS | Bergen | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/4a9bbd9d-39ed-47ba-a4c1-6aaccbd87cfa"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Distributed Systems Engineer | Relace | San Francisco | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/relace/c4e401c2-1bbf-4d46-9a37-da98839bfea0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Fluid Systems Engineer, Production (Starship) | SpaceX | Starbase, TX | 1 | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8906243002?gh_jid=8906243002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Investment Banking - AI Research (MBA Intern) | Julius AI | Remote | 2 | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/julius/8e228c39-4a79-4202-bdbf-dddb703693cc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-20 · 10 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Summer 2027 Intern - AI Research | Salesforce | California - Palo Alto | Not specified | ✅ Yes | 37% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/External_Career_Site/job/California---Palo-Alto/Summer-2027-Intern---AI-Research_JR365111-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027 Intern - AI Research | Salesforce | California - Palo Alto | Not specified | ✅ Yes | 37% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Futureforce_Internships/job/California---Palo-Alto/Summer-2027-Intern---AI-Research_JR365111"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, New Grad - Quora (Remote) | Quora | Remote - Multiple Locations | 0-2 | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/quora/5494e6a1-a973-46af-b9f3-57208eb91b52"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Product Data Scientist - Youth, Families and Learning | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/1f148786-2e00-472a-96b9-0b29015980e1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, TPU Compilers | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/0a6f6736-8743-4528-b17c-4e1f4f8ea45c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Resident | RoboForce | Milpitas, CA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/roboforce/jobs/5459229008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Mobile Software Engineer Intern - Summer 2027 | Skydio | San Mateo, California, United States | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/skydio/8a237302-3fe8-4403-b32b-7690f333ba52"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Gradial | Seattle, WA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/gradial/jobs/4459656009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Solution Design Generalist | Zensors | San Francisco | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/Zensors/3124ef2e-3493-492e-afca-9ff8223a9b15"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend, AI Spend Management | Ramp | New York, NY (HQ) | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ramp/b7514711-8a29-4bd2-a97a-967be14e336f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-19 · 17 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Internship - Query Engines | Palantir | New York, NY | Not specified | ✅ Yes | 15% | <a href="https://jobs.lever.co/palantir/da774f81-c98c-4dcf-9b9c-949fd7d90a13"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, New Grad - Query Engines | Palantir | New York, NY | 0-2 | ✅ Yes | 15% | <a href="https://jobs.lever.co/palantir/90329118-d9b7-4b96-acdf-13377e3196ac"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Research Intern (Summer 2027) | Scale AI | New York, NY; San Francisco, CA | Not specified | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/scaleai/jobs/4735665005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Internship, AI for Science | The Allen Institute for AI | Seattle, WA | Not specified | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/thealleninstitute/jobs/8293615"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Machine Learning - World Models and RL Post-Training | Waymo | Mountain View, California, United States | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8283558"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Research Scientist, Visual Reasoning | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8292367"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior/Middle Backend Engineer (Go) | Xsolla | Baku | 0-2 | ❌ No | 30% | <a href="https://jobs.lever.co/xsolla/db1bd372-e92d-4c29-a4fc-f5be2a28c033"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Chip Simulation Software Engineer | Etched.ai | San Jose | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/Etched/29b303b2-f1a5-4799-a0b2-e86e28289a9b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, CI/CD & ML Infrastructure | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/a5dd77a2-9ab1-4165-98aa-c7bb0260985b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist (Biostatistics) - Remote, USA | Calyxo | Remote, USA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/calyxo/jobs/5267629007?gh_jid=5267629007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer | impact.com | Columbus, OH | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/impact/jobs/8879720002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| IT Systems Engineer, Client Platform Engineer, ChromeOS | Anthropic | Boston, MA; Remote-Friendly (Travel-Required) \| San Francisco, CA \| Seattle, WA \| New York City, NY; Washington, DC | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5456018008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend — Dots | OpenAI | New York City | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/341a5ad4-9134-4bad-88e1-2ce0f70bf519"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Developer Platform | Notion | San Francisco, California | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/notion/8c0bf773-e536-45c9-9a6c-8ee478148cc8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Requirements and Systems Engineer | Accenture | Albuquerque, NM | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/accenturefederalservices/jobs/4723049006?gh_jid=4723049006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics Applied Scientist, Active Perception | Field AI | Irvine, CA | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/field-ai/061afcd1-8097-4b30-9a13-804ff77914a0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics Applied Scientist, Spatio-Temporal Scene Understanding & Memory | Field AI | Irvine, CA | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/field-ai/f9f0a9b0-b8b3-4e1e-82c4-9f2ee11e23c8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-18 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Motion Planning | DiDi Global | San Jose, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/didi/jobs/8299704"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-17 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied Scientist, Experimentation — New Graduate PhD | DoorDash | California, CA; San Francisco, CA; Seattle, WA; New York,NY | 0-2 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8294468"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| SDK Platform Engineer | Faraday Future | El Segundo, California, United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/faradayfuture/jobs/8036218003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Digital Native AI Account Executive | AssemblyAI | New York | 2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/assemblyai/jobs/4744900005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Digital Native AI Account Executive | AssemblyAI | San Francisco | 2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/assemblyai/jobs/4743063005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-16 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer | Accenture | Washington, DC | Not specified | ❌ No | 33% | <a href="https://boards.greenhouse.io/accenturefederalservices/jobs/4722607006?gh_jid=4722607006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Generative AI Applications Engineer (Agents & RAG) | Accenture | Washington, DC | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/accenturefederalservices/jobs/4722621006?gh_jid=4722621006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Full Stack (Card Acquisition) | Affirm | Remote US | 1.5 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8032173003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Full Stack — Dots | OpenAI | New York City | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/dbe79b89-e593-44b3-8aec-c667f7134445"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Safety Residency — Scale Labs Preparedness & Policy (SLPreP) | Scale AI | United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/scaleai/jobs/4744402005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-15 · 18 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer | Hive | Seattle | 2 | ❌ No | 41% | <a href="https://jobs.lever.co/hive/8977b31f-787d-4b17-ab00-5825764774fe"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | Hive | San Francisco | 2 | ❌ No | 41% | <a href="https://jobs.lever.co/hive/b60b0f85-8aed-4751-9f2c-5b92060c64a2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quantitative Software Engineer (DV Commodities) | DV Trading | New York | 2 | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/dvtrading/jobs/4744268005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, ML Infrastructure (MDX) | DoorDash | San Francisco, CA; Sunnyvale, CA; Seattle, WA | 2 | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8283735"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Data Scientist, Personalization & Machine Learning | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/5dce6671-9aa8-4c49-b263-b175a2a927f8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Client Platform Engineer | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/329fe50f-7701-4f07-982d-a4e10cbec236"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Customer Facing Applied AI | Addepar | Remote, USA | 2 | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/addepar1/jobs/8879308002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer | Abby Care | San Francisco | 2 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/abby-care/8b476294-6286-4292-8836-329db2128f89"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist, Intern (PhD) | Duolingo | New York, NY; Pittsburgh, PA | Not specified | ❌ No | 26% | <a href="https://careers.duolingo.com/jobs/8888848002?gh_jid=8888848002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Launch Software | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8893016002?gh_jid=8893016002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Schonfeld | New York, New York, United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/schonfeld/jobs/8285213"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer / DevOps | Hive | San Francisco | 2 | ❌ No | 22% | <a href="https://jobs.lever.co/hive/2c362789-c417-4d8c-bef5-d5fe1a5969ac"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployed Software Engineer | Hive | San Francisco | 1 | ❌ No | 19% | <a href="https://jobs.lever.co/hive/55154d4d-bd3e-4f83-9ec3-982da1e8da42"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Frontend | Hive | San Francisco | 1 | ❌ No | 19% | <a href="https://jobs.lever.co/hive/4947a174-d218-4c83-be26-89b1e889dc16"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Frontend | Hive | Seattle | 1 | ❌ No | 19% | <a href="https://jobs.lever.co/hive/818e2024-c973-4cf7-84fd-7b14bd3a24f8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Backend | Hive | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/hive/3a98cf1f-5f78-43a7-b160-da01d1127b0d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Backend | Hive | Seattle | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/hive/048a7a1a-b9c2-4d81-8b09-bb3a799588a6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Jr. AI Developer - Korean Bilingual MUST | SBT Global | Plano, TX, United States | 0-2 | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/SBTGlobalInc/3743990016165776"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-14 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| FinOps Data Engineer | Supabase | Remote, Global | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/supabase/73ddf93b-fe0c-455d-ba27-cdde0d3fb94f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Forward Deployed Engineer - Software Engineer - USA | ElevenLabs | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/ElevenLabs/6c4c57c1-ec72-42ba-af3a-eb7aebbde2e6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist | Persona | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/persona/6069ae62-74ea-4d48-8832-2863dbc27805"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Weekend Systems Engineer | Virtu Financial | Austin, TX | 1 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/virtu/jobs/8885314002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Video Creator | HeyGen | Los Angeles, San Francisco | 1 | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/heygen/jobs/5265289007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-13 · 13 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| 2027 Summer Intern, MS/PhD, Machine Learning, Planning/Prediction | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 37% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8279620"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Implicit Signals | OpenAI | San Francisco | Not specified | ❌ No | 33% | <a href="https://jobs.ashbyhq.com/openai/a01fc9ed-de08-4326-9206-4ee3f08000dc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern - Summer 2027 | Skydio | San Mateo, California, United States | Not specified | ❌ No | 33% | <a href="https://jobs.ashbyhq.com/skydio/79fdda46-4ff5-42c7-b208-55f2084cdb8c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Developer (AI Engineering) | Xsolla | Vladivostok | 0-2 | ❌ No | 30% | <a href="https://jobs.lever.co/xsolla/d370a7d6-0923-441a-8af3-f5526d3d061c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer | Strata Decision Technology | Chicago, IL | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/stratacareers/jobs/8030865003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Spark Platform | DoorDash | San Francisco, CA; Sunnyvale, CA; Seattle, WA; New York City, NY | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8192190"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Platform | DoorDash | San Francisco, CA; Sunnyvale, CA; Seattle, WA; New York City, NY | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8191886"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GTM Engineer - Data Platform | Modal | New York | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/modal/dd6fe63b-8265-474e-b1f0-fcc1c5a28daf"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics Research, Embodied AI Intern (Spring & Summer 2027) | Field AI | Irvine, CA | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/field-ai/ef35c537-b864-479f-9dbe-b30429ac7704"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Applied AI | Column | San Francisco, CA | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/column/5d465c7c-9e05-4ec0-83fc-4bb3ea6105d0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer, Browser Isolation | Cloudflare | Hybrid | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8276155?gh_jid=8276155"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer, DNS | Cloudflare | Hybrid | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8275392?gh_jid=8275392"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GTM Systems Engineer | Base Power | Austin, TX | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/base-power/f2061575-5656-4117-88b5-8745d490da63"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-12 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Scientist | KAYAK | Zurich Office | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/kayak/b50015a4-b1c0-4220-b098-f752cfec826c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer (Physics-based) | Root Access | New York City | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/root-access/6ab61b1c-b92d-4189-86fc-9dc98d5a69ce"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Filevine | Bratislava | 1 | ❌ No | 19% | <a href="https://jobs.lever.co/filevine/21fbe868-f78e-449d-9ad0-efd5f752c383"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer - Compute | Neuralink | Austin, Texas, United States; South San Francisco, California, United States | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/neuralink/jobs/8027961003?gh_jid=8027961003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Engineer, New PhD Graduate | Duolingo | New York, NY; Pittsburgh, PA | 0-2 | ❌ No | 4% | <a href="https://careers.duolingo.com/jobs/8881612002?gh_jid=8881612002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-09 · 8 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| ML Engineer, Platform | Physical Intelligence | San Francisco | Not specified | ✅ Yes | 30% | <a href="https://jobs.ashbyhq.com/physicalintelligence/14586c10-d913-43c5-8f7c-c77b5c438e4c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI Operations | Suno | Boston | 2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/suno/f19de1aa-0965-43db-acbe-b6917e268ff0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Early Career Systems Engineer | Anduril | Boston, Massachusetts, United States; Boulder, Colorado, United States; Costa Mesa, California, United States; Foothill Ranch, California, United States; Huntsville, Alabama, United States; Reston, Virginia, United States; Seattle, Washington, United States; Washington, District of Columbia, United States | 0-2 | ❌ No | 19% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5262340007?gh_jid=5262340007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Model | Roblox | San Mateo, CA, United States | 2 | ❌ No | 19% | <a href="https://careers.roblox.com/jobs/8159857?gh_jid=8159857"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer Intern | Arcesium | New York | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/arcesiumllc/jobs/5257199007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Engineer, Calibration, Localization, and Mapping | Field AI | Boston, MA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/field-ai/9524c7c2-8be2-4463-afe3-7c1c60f7e6f2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (New Grad) | Aurelian | Seattle | 0-2 | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/aurelian/a2bc965f-d639-41f7-946a-67c05c22e04e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Employee Benefit Specialist – Data Analytics | Conner Strong & Buckelew | Camden, New Jersey, United States | 2 | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/connerstrongbuckelew/jobs/4425616009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-08 · 15 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| [2027] Applied Scientist - PhD Intern | Roblox | San Mateo, CA, United States | Not specified | ❌ No | 33% | <a href="https://careers.roblox.com/jobs/8242621?gh_jid=8242621"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Intern - Labs (Summer 2027) | DoorDash | San Francisco, CA; Sunnyvale, CA | 2 | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8263774"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Machine Learning, Planning/Prediction | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8262154"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Data Scientist - PhD Intern | Roblox | San Mateo, CA, United States | 1 | ❌ No | 30% | <a href="https://careers.roblox.com/jobs/8242619?gh_jid=8242619"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Scientist, Computational Pathology | ArteraAI | Remote-US | 1 | ❌ No | 30% | <a href="https://jobs.lever.co/artera/e69fa8b3-ecad-4f6a-b8b6-77d6542dfbe1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Core Platforms | Bot Auto | Houston, TX | 2 | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/botauto/jobs/5448119008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | Semgrep | San Francisco Office | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/semgrep/8e64dc7f-e925-4361-86d5-b01ee518c987"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Frontend Software Engineer, ChatGPT Space | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/1f99d5d3-4512-4247-aaba-3133a3dabf5a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I - Community Growth | Twitch | San Francisco, CA | 1 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8879673002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern/Co-op - Spring 2027 | SoloPulse | Peachtree Corners, GA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/solopulseco/1b36afea-e8eb-4cea-a6e9-0afc384d06ef"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agentic Discovery | Cloudflare | In-Office | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8264687?gh_jid=8264687"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend - Security | Base Power | Austin, TX | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/base-power/3fea4f0f-4ff4-434a-8df7-53dc247a61b4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Engine Systems | Roblox | San Mateo, CA, United States | 1 | ❌ No | 15% | <a href="https://careers.roblox.com/jobs/8159854?gh_jid=8159854"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Informed Delivery Mobile Application Developer | Accenture | Washington, DC | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/accenturefederalservices/jobs/4719209006?gh_jid=4719209006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Electrical Test Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8857314002?gh_jid=8857314002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-07 · 13 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Engineer - Talent Acquisition Operations | Palantir | New York, NY | 1 | ✅ Yes | 19% | <a href="https://jobs.lever.co/palantir/1b690123-1766-4e75-a0ef-0f58afa864b4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Applied ML Scientist - 1087 | Lightcast | Moscow, ID | Not specified | ❌ No | 44% | <a href="https://jobs.lever.co/economicmodeling/ac72eba1-48f4-46e5-b0c6-93b6780b2618"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Software Intern (USA) | Tenstorrent | Austin, Texas, United States; Santa Clara, California, United States | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/tenstorrentuniversity/jobs/5258901007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML PhD Intern (Summer 2027) | Sigma Computing | New York, New York | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/sigmacomputing/jobs/8015269003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer, Employee Experience | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8873383002?gh_jid=8873383002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Web3 Backend | Robinhood | Menlo Park, CA; New York, NY | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/robinhood/jobs/8258305?t=gh_src=&amp;gh_jid=8258305"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Software Engineer (New Grad) – Remote | SpruceID | United States | 0-2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/spruceid/3d182b7f-482e-45b2-8668-f04f0b5fda8e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Software Intern - Cloud, Infrastructure & Data Centre Deployment (USA) | Tenstorrent | Austin, Texas, United States; Santa Clara, California, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/tenstorrentuniversity/jobs/5256686007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cloud Platform Engineer | Sonar | Geneva | 2 | ❌ No | 15% | <a href="https://jobs.lever.co/sonarsource/cea00267-a79c-486b-8e6d-e67b89917101"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| LLM Inference Systems Engineer | Hippocratic AI | Menlo Park, CA | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/Hippocratic%20AI/5f6ec723-fb80-4144-b1c1-3b63ea04f8a9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Flight Software Engineer – Command & Control | Hermeus | Atlanta, GA | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/hermeus/759a5648-15cb-45aa-9fbe-616b953f9fcf"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Hardware Intern - Architecture, AI HW & SoC (USA) | Tenstorrent | Austin, Texas, United States; Boston, Massachusetts, United States; Fort Collins, Colorado, United States; Santa Clara, California, United States | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/tenstorrentuniversity/jobs/5256691007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full-Stack Engineer - Creative Agents | ElevenLabs | Remote | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ElevenLabs/35813150-a851-4821-b732-a037b4e6c4fe"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-06 · 20 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| PhD Machine Learning Software Engineer Intern (Summer 2027) | Lyft | San Francisco, CA | Not specified | ✅ Yes | 37% | <a href="https://app.careerpuck.com/job-board/lyft/job/8817974002?gh_jid=8817974002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer ($400k - $600k salary) | Baton Corporation | New York | Not specified | ❌ No | 41% | <a href="https://jobs.ashbyhq.com/batoncorporation/ef5dba80-b476-4a1d-8da3-5d6377ccd1cc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/ML PhD Intern (Summer 2027) | Sigma Computing | San Francisco, CA | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/sigmacomputing/jobs/7861424003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Supplier Quality Data Analytics Engineer | Anduril | Costa Mesa, California, United States | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5244483007?gh_jid=5244483007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Fleet Platform | Path Robotics | Columbus, Ohio | 2 | ❌ No | 22% | <a href="https://boards.greenhouse.io/pathrobotics/jobs/8870735002?gh_jid=8870735002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Systems Engineer Intern | Anduril | Boston, Massachusetts, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Reston, Virginia, United States; Seattle, Washington, United States | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5257690007?gh_jid=5257690007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Product Platform Security | Rubrik | Palo Alto, CA | 2 | ❌ No | 19% | <a href="https://www.rubrik.com/company/careers/departments/job.8243737?gh_jid=8243737"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Life Sciences | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/4f0d64b8-bfa7-4c30-9972-a10d74b49075"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Shop/Feed Ads | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/4d7145cf-ef4e-4a39-b1ef-b58e4e5c06d2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI-First Engineering Intern | Xsolla | Baku | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/xsolla/b2615794-a2c1-4224-9d95-46a890f2a125"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Grad 2027 | Pure Storage | Santa Clara, California | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8249851"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (2027) | Cloudflare | In-Office | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8245197?gh_jid=8245197"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Summer 2027) | Pure Storage | Santa Clara, California | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8249749"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics & Computer Vision Integration Engineer | TSMG | Lviv | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/tsmg/ad0e4f1a-42a0-4e89-a727-f20268e03296"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Medical Imaging | Neuralink | Austin, Texas, United States | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/neuralink/jobs/8014659003?gh_jid=8014659003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Software Updates | Nuro | Mountain View, California (HQ) | 2 | ❌ No | 11% | <a href="https://nuro.ai/careersitem?gh_jid=8230855"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, Data Center Engineering (Starmind) | SpaceX | Bastrop, TX | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8871006002?gh_jid=8871006002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Early Career (NYC) | Affirm | New York, New York, United States | 0-2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8008649003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Early Career (SF) | Affirm | San Francisco, California, United States | 0-2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8010617003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Mechanical Systems Engineer | Vulcan Elements | Benson, NC | Not specified | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/vulcanelements/jobs/5437129008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-05 · 8 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| PhD Intern, AI Applied Scientist (2027) | Figma | San Francisco, CA • New York, NY | Not specified | ❌ No | 33% | <a href="https://boards.greenhouse.io/figma/jobs/6207801004?gh_jid=6207801004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, BS/MS/PhD, Software Engineer, Eval Data Infra | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8257205"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer | Path Robotics | Columbus, Ohio | 2 | ❌ No | 30% | <a href="https://boards.greenhouse.io/pathrobotics/jobs/8868497002?gh_jid=8868497002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Inference Performance | Baseten | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/baseten/7cb19a05-8e5b-44cf-b3e7-19949e2eff04"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer Co-op | Found Energy | Cambridge, MA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/foundenergy/jobs/4719227006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer — GPU Kernel | Institute of Foundation Models | Sunnyvale, CA | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/ifm-us/29135b52-e2e0-47de-a373-697cd2f9c53c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, EPD Ads | Pinterest | San Francisco, CA; Palo Alto, CA; Seattle, WA; New York, NY; Remote, US | 2 | ❌ No | 19% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8227344"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Red Teamer (Remote) | Handshake | Remote (USA) | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/handshake/7788a34b-f112-467a-ba9a-b8245f8fccfb"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-03 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Product Designer (AI Native) | Pika | US remote | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/pika/cc4dffe4-2cad-4287-a28b-b875ee35b541"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-02 · 6 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Core Software Engineer | E-Space | Santa Clara, CA | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/espace/5f7afa91-398e-4a30-ac9f-b6f6e04d02fa"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Growth | Numeral | New York | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/numeral/4019093f-a90b-476a-82af-c8a2bcf289d1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Infrastructure Platform | Chime Financial | Chicago, IL, USA; New York, NY, USA; San Francisco, CA, USA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/chime/jobs/8859182002?gh_jid=8859182002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Mobile SDK | Cloudflare | Hybrid | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8248635?gh_jid=8248635"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Summer 2027), Early Career | Affirm | San Francisco, California, United States | 0-2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/affirm/jobs/8011590003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Vice President, Product Management, Managed AI | Crusoe | San Francisco, CA - US | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/Crusoe/40d87d12-e3b2-4d42-ac31-3316798dbb32"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-10-01 · 18 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| PhD Data Scientist, Intern | Stripe | New York, Seattle, South San Francisco HQ | Not specified | ✅ Yes | 22% | <a href="https://stripe.com/jobs/search?gh_jid=8194283"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analyst, Intern | Stripe | New York, Seattle, South San Francisco HQ | Not specified | ✅ Yes | 15% | <a href="https://stripe.com/jobs/search?gh_jid=8194291"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Master's Machine Learning Internship 2027 (USA) | Pinterest | San Francisco, CA, US; Palo Alto, CA, US; Seattle, WA, US; New York, NY, US | Not specified | ❌ No | 37% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8138090"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| PhD Machine Learning Internship 2027 (USA) | Pinterest | San Francisco, CA, US; Palo Alto, CA, US; Seattle, WA, US; New York, NY, US | Not specified | ❌ No | 37% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8140140"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Summer 2027 AI Engineer Intern | Datacor | Remote, US | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/datacor/jobs/5242412007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Intern 2027 (Zurich) | Pinterest | Zurich, CH | Not specified | ❌ No | 33% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8214757"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, MS/PhD, Machine Learning, Driver Refinement Foundations | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8243556"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer, Manufacturing Systems | SpaceX | Bastrop, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8861910002?gh_jid=8861910002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Value Engineer (AI-Driven Data Science & Analytics) - Orbit Program | Celonis | Raleigh, US, North Carolina | 1 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/celonis/jobs/7885881003?gh_jid=7885881003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Computational Geometry Software Engineer | Hadrian | Los Angeles, CA | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/hadrian-automation/3e8d001a-5df7-49ee-ab64-79c3c914545b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Platform | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8859566002?gh_jid=8859566002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer, Hardware & Consumer Devices | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/c25fd30e-056e-4a26-af80-7ea1074fc56e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Master's Data Science Internship 2027 (USA) | Pinterest | San Francisco, CA, US; Palo Alto, CA, US; Seattle, WA, US; New York, NY, US | Not specified | ❌ No | 22% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8138097"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| MFG Test Development Software Engineer | Pure Storage | Santa Clara, California | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8244460"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| PhD Data Science Internship 2027 (USA) | Pinterest | San Francisco, CA, US; Palo Alto, CA, US; Seattle, WA, US; New York, NY, US | Not specified | ❌ No | 22% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8140169"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Machine Learning | Ema | Vancouver, BC | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/ema/85fe8e2a-c480-4a3b-8f31-ef231ad21f8c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Engineer – Calibration, Localization, and Mapping | Field AI | Irvine, CA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/field-ai/ad7999a2-3ce7-4231-935c-e14a8d2c5d96"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Mobile Core (Android) | Notion | San Francisco, California | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/notion/d82a0b31-59b8-4699-ae8d-6fb3fe47518c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-30 · 5 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer – Mobile Team | Snowflake | US-CA-Menlo Park | 2 | ✅ Yes | 11% | <a href="https://jobs.ashbyhq.com/snowflake/16d130a1-4014-4458-829f-ea2ba48d366d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Intern, Enterprise Agent Development | GenScript | Piscataway, New Jersey, United States | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/genscript/jobs/5253581007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Applied AI | Brain Co. | New York City, NY | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/brainco/0d74048b-e0e7-4f2d-bc9f-3660f3545ac2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Platform | Brain Co. | New York City, NY | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/brainco/61b10a68-9cf6-47d9-b19b-ca9b817fc264"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| RF Silicon Software Engineer (RFIC Engineering) | SpaceX | Redmond, WA | 1 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8856971002?gh_jid=8856971002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-29 · 18 roles · 3 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - SnowConvert AI | Snowflake | US-CA-Menlo Park | Not specified | ✅ Yes | 22% | <a href="https://jobs.ashbyhq.com/snowflake/2a928b93-a5d4-4285-a92c-032fb389faa2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Engineer, Enterprise Engineering | Stripe | N/A | 2 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8214618"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Engineer, Enterprise Engineering | Stripe | N/A | 2 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8214616"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Implicit Signals | OpenAI | San Francisco | Not specified | ❌ No | 37% | <a href="https://jobs.ashbyhq.com/openai/c7bcdaec-9714-44b0-8ba8-adc824594b54"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | Latent | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/latent/233bbaac-d589-49f4-a8eb-6bb16673b060"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist | Latent | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/latent/648fa6e1-52b8-4c43-8cf9-ab80260ecb1d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist I | PingWind | Remote | 1 | ❌ No | 22% | <a href="https://jobs.lever.co/pingwind/6929b4ea-eb16-47be-b83d-8ea5a02a7864"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer / Research Scientist, RL Frontiers | Anthropic | San Francisco, CA \| New York City, NY \| Seattle, WA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5438044008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Alt | The Job Sauce | Remote | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/The%20Job%20Sauce/0d567110-4abf-4582-8063-502197e03825"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer, Beneficial Deployments, Life Sciences (Molecular Design) | Anthropic | San Francisco, CA \| New York City, NY | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5437172008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Backend Engineer | Trading212 | Sofia | 0-2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/trading212/4ece0a7b-c53e-4771-a8fd-ef82495226c1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Mid Backend Engineer | Trading212 | Sofia | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/trading212/ab06e0c4-acc1-4ede-862d-1630efeefcd3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Open Source Server | Temporal | United States (Remote) | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/temporal/81cc8698-59f8-418a-85fd-1fc154b33ee4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Frontend Engineer | Trading212 | Sofia | 0-2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/trading212/ba789615-ee3c-477b-8fe6-1974c480c2da"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Mid Frontend Engineer | Trading212 | Sofia | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/trading212/bd9e8f64-77e6-4fc8-93f8-bcd27ac834d3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Humanoid Whole Body Learning | Field AI | Boston, MA | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/field-ai/09def7d8-26bf-451f-a4f2-bd8fd4c5f5cf"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Inference Platform Engineer | DRW | Chicago | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/drweng/jobs/8230509"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform Engineer | Dedalus Labs | San Francisco | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/dedalus-labs/0974c2d3-2e49-4a09-b6ad-e0b1c5223f2f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-28 · 9 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied Scientist Intern, PhD (Summer 2027) | Lyft | San Francisco, CA | Not specified | ✅ Yes | 30% | <a href="https://app.careerpuck.com/job-board/lyft/job/8843341002?gh_jid=8843341002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Machine Learning Research, Planning/Prediction | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 37% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8237997"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Launch Software | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8849598002?gh_jid=8849598002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI Systems (United States) | AI Fund | United States | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/AIFund/2b6bdd20-f29b-468d-8d07-41b59f2332b6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Multimodal AI Model Optimization Research Engineer | Tavus | Remote | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/tavus/08ba99c2-3cc2-4d7f-8c4c-b16a1900a88d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Product Velocity | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/9909555b-3dc4-4ba2-859e-43eae7c97a34"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Analyst | Confido | NYC Office | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/confido/f455c33f-5721-4bfb-9deb-0aeb9c0ea407"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer | REGENT | North Kingstown, Rhode Island, USA | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/REGENT/532aa378-26fa-4c89-af83-573feedd09dd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Platform Product Owner / Business Analyst | MARGO | Warsaw | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/margo-group/227cc1e8-7106-441b-af26-436cbdf9caa8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-26 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Software Engineer, Manufacturing Systems | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8848609002?gh_jid=8848609002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Manufacturing Infrastructure | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8848613002?gh_jid=8848613002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cloud Infrastructure Engineer | Salient | SF Headquarters | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/salient/f88db9d8-cadb-453d-9ee4-76576c379eb0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-25 · 9 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - Postgres | Snowflake | US-CA-Menlo Park | 2 | ✅ Yes | 19% | <a href="https://jobs.ashbyhq.com/snowflake/6e96b818-2350-4601-8bdd-7ddd6c4a5f6d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data & AI Intern | Copart | Dallas, TX - Headquarters | Not specified | ❌ No | 67% | <a href="https://copart.wd12.myworkdayjobs.com/en-US/copart/job/Dallas-TX---Headquarters/Data---AI-Intern_JR111596"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Intern (PhD) - Summer 2027 | DoorDash | San Francisco, CA; Sunnyvale, CA ; New York City, NY; Seattle, WA | Not specified | ❌ No | 48% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8233953"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, MS/PhD, Software Engineer, Sys Intel & Machine Learning | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 37% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8233746"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend (Python/C++) | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8845089002?gh_jid=8845089002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist - Human-AI Systems | Snorkel AI | New York City, NY (Hybrid); San Francisco, CA (Hybrid) | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/snorkelai/jobs/6208895004?gh_jid=6208895004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Embedded | Skydio | San Mateo, California, United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/skydio/d415cf2b-616c-459e-9c5f-58a1b2c4a1bb"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Perception Software Engineer, Autonomous Driving | Lucid Motors | Newark, CA | Not specified | ❌ No | 19% | <a href="https://lucidmotors.com/careers/search/5242880007?gh_jid=5242880007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Climate Modeling | The Allen Institute for AI | Seattle, WA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/thealleninstitute/jobs/8234335"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-24 · 14 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Robot Interfaces | Physical Intelligence | San Francisco | Not specified | ✅ Yes | 15% | <a href="https://jobs.ashbyhq.com/physicalintelligence/86237337-963a-4e0e-bcf7-82d366e5f0fc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Intern (Masters) - Summer 2027 | DoorDash | San Francisco, CA; Sunnyvale, CA ; New York City, NY; Seattle, WA | Not specified | ❌ No | 48% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8204111"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Core Experimentation | OpenAI | Seattle | Not specified | ❌ No | 41% | <a href="https://jobs.ashbyhq.com/openai/9d4d2727-27f3-4a63-857c-a96466130645"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Research Scientist, Foundation Models | Waymo | Mountain View, CA, USA | Not specified | ❌ No | 26% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8227640"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| CRDT Software Engineer - Product | WebAI | Remote Office | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/webAI/ac849bd2-1fd6-4fef-bbbb-a903d3813214"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics Software Engineer | RoboForce | Milpitas, CA | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/roboforce/jobs/5434733008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Access | Roblox | San Mateo, CA, United States | Not specified | ❌ No | 15% | <a href="https://careers.roblox.com/jobs/8168881?gh_jid=8168881"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| DSP Software Engineer | E-Space | Santa Clara, CA | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/espace/134f3928-5b13-41dd-af7e-83a5436a10be"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer II | CesiumAstro | El Segundo, CA | 2 | ❌ No | 11% | <a href="https://jobs.lever.co/CesiumAstro/82062dc6-9c65-4efb-9439-089655585bb4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer II | CesiumAstro | Westminster, CO | 2 | ❌ No | 11% | <a href="https://jobs.lever.co/CesiumAstro/12513ce9-7d92-4821-8d78-c3a9fa045da1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer II | CesiumAstro | Austin, TX | 2 | ❌ No | 11% | <a href="https://jobs.lever.co/CesiumAstro/b96bc61b-9dbe-4cc3-bcef-41223b7feec5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer II - Satcom | CesiumAstro | Westminster, CO | 2 | ❌ No | 11% | <a href="https://jobs.lever.co/CesiumAstro/faaa9fff-1404-4b4c-908b-fe79d2c653fa"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Components) | SpaceX | Hawthorne, CA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8842775002?gh_jid=8842775002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer II | CesiumAstro | Westminster, CO | 2 | ❌ No | 7% | <a href="https://jobs.lever.co/CesiumAstro/9ecbc8e5-007a-42a2-a7ca-56a27bfe59a1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-23 · 9 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Software Engineer | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8837547002?gh_jid=8837547002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer (Components) | SpaceX | Hawthorne, CA | 2 | ❌ No | 22% | <a href="https://boards.greenhouse.io/spacex/jobs/8839057002?gh_jid=8839057002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Security Engineering | Bot Auto | Houston, TX | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/botauto/jobs/5433415008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer | Modal | New York | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/modal/a518f2cd-e0c7-4105-9004-d7971f7b1daf"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Autonomy Platform Engineer | DoorDash | San Francisco, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8225722"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality control specialist for AI/ ML with Czech language | TSMG | Remote in Czech Republic | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/92576236-c919-44b9-9fb7-0f59f718c5c2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality control specialist for AI/ ML with English (US) language | TSMG | Remote in US | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/aa9cf247-5bd7-49dc-a797-0f01c74be617"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality control specialist for AI/ ML with Hungarian language | TSMG | Remote in Hungary | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/99b9a6eb-0776-4e23-a689-44942747b6d4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality control specialist for AI/ ML with Khmer language | TSMG | Remote in Cambodia | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/47560314-a1f3-4c3d-b52f-d514126d2e7b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-22 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Scientist | Newton Research | Greater Boston Area | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/newtonresearch/jobs/5430842008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, PhD, Data Science | Waymo | Mountain View, CA, USA; San Francisco, CA, USA | Not specified | ❌ No | 30% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8221956"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Marketing Data Scientist | SoFi | United States | 2 | ❌ No | 19% | <a href="https://sofi.com/careers/job/8002649003?gh_jid=8002649003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Roku | San Jose, California | 1 | ❌ No | 15% | <a href="https://www.weareroku.com/jobs/8223823?gh_jid=8223823"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Roku | San Jose, California | 2 | ❌ No | 15% | <a href="https://www.weareroku.com/jobs/8221787?gh_jid=8221787"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Enterprise Systems Intern (Summer 2027) | Astranis | San Francisco, CA | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/astranis/jobs/4705610006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Backend Intern (Summer 2027) | Astranis | San Francisco, CA | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/astranis/jobs/4705214006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Simulation Software Engineer (Vehicle Engineering) | SpaceX | Hawthorne, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8829312002?gh_jid=8829312002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, C++ (Simulations) | SpaceX | Hawthorne, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8829309002?gh_jid=8829309002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Simulations (Vehicle Engineering) | SpaceX | Hawthorne, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8829307002?gh_jid=8829307002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality Systems Engineer | Divergent Technologies | Torrance, California, United States | Not specified | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/divergent/jobs/5430801008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-21 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer, Monetization AI/ML | OpenAI | San Francisco | Not specified | ❌ No | 48% | <a href="https://jobs.ashbyhq.com/openai/80f9f564-d789-47bc-91c3-3babf5a1a33d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Summer Intern, MS/PhD, Software/ML Engineer, Simulation | Waymo | Mountain View, California, USA | Not specified | ❌ No | 33% | <a href="https://careers.withwaymo.com/jobs?gh_jid=8221851"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Software Engineer with Accounting Experience (Peru) | Sezzle | Peru | 0-2 | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/sezzle/jobs/8001111003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Scientist II | Expedia Group | Austin Domain 11 - HomeAway; Washington - Seattle Campus | Not specified | ❌ No | 30% | <a href="https://expedia.wd108.myworkdayjobs.com/en-US/private/job/Austin-Domain-11---HomeAway/Machine-Learning-Scientist-II_R-109347-2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| PhD Intern, Data Science (2027) | Figma | San Francisco, CA • New York, NY | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/figma/jobs/6200626004?gh_jid=6200626004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I | TeleTracking | Pittsburgh, PA | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/teletrackingtechnologiesinc/jobs/5425154008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Flight Software Engineer (Early) | Apex | Los Angeles | 1 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/apex-technology-inc/a78c2ffd-bbaf-4884-b5a1-09631798f655"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist | Roboflow | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/roboflow/3962be8a-60e3-4fc3-9bb6-3a84addb8e08"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Plugin Ecosystem | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/e42305bf-2266-4dff-82ad-42be7ddac495"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer: Platform | Rogo | New York City | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/Rogo/04777127-53d6-49cb-9372-4332280857a1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Specialist - (Najran) Saudi Arabic | RWS | Riyadh | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/11d15836-0078-4acb-9ce5-fc0fe3f4809a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-19 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Analytics Engineer II | Pinterest | San Francisco, CA, US; Remote, US | 2 | ❌ No | 26% | <a href="https://www.pinterestcareers.com/jobs/?gh_jid=8213988"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-18 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Analyst, Exploration | DRW | Chicago, New York City | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/drweng/jobs/8189760"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer | Campfire | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/campfire/2b30b7a1-3649-40e5-804a-ea07bfc94318"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data Intelligence | Augmodo | United States | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/augmodo/34eb5835-cc56-4f7c-a1b0-7da45b2da72d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Controls Software) | SpaceX | Starbase, TX | 1 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8822280002?gh_jid=8822280002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-17 · 7 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied AI, Analytics & Data Science Intern Summer Opportunities (May-Aug 2027) | SharkNinja | Miami, Florida, United States; Needham, MA, United States | Not specified | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4713808006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI & Analytics Spring Opportunities (Jan-Jun 2027) | SharkNinja | Miami, Florida, United States; Needham, MA, United States; New York, New York, United States | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4713793006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Internal Audit (All Levels) | Fieldguide | San Francisco, CA or Remote (USA) | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/fieldguide/c7af5e2a-7522-4c8c-91f0-2c3542d42548"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Front End Software Engineer, Consumer Engineering | Reddit | Remote - United States | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/reddit/jobs/8147559"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agents (Internal Audit) | Fieldguide | San Francisco, CA | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/fieldguide/5147ad09-1d4e-4cbf-93b0-b584ff46ce74"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (2027) - Austin, TX | Cloudflare | In-Office | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8199958?gh_jid=8199958"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, CDN Configuration Group | Cloudflare | Hybrid | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8188899?gh_jid=8188899"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-16 · 12 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI/Machine Learning Engineering Intern | Gecko Robotics | New York City | Not specified | ❌ No | 44% | <a href="https://jobs.ashbyhq.com/gecko-robotics/c097505b-0a28-4a33-a917-268f463641e8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Internship | Kitware | Clifton Park, New York | Not specified | ❌ No | 37% | <a href="https://jobs.lever.co/kitware/ff25a349-a362-45d2-b1e4-2487c1df4f75"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Human-Centered AI Research Intern, Causal Reasoning Models (Winter 2027) | Toyota Research Institute | Los Altos, CA | Not specified | ❌ No | 37% | <a href="https://jobs.lever.co/tri/6433edb6-76be-409f-9a73-9b9d9c207f9f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Forensics | Pure Storage | Santa Clara, California | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/purestorage/jobs/8018603"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer - Delivery | Beghou Consulting | Hyderabad | 2 | ❌ No | 19% | <a href="https://jobs.lever.co/beghouconsulting/6147f58e-abfb-4e4c-aed2-4c982b2adaf2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| SDE IV (ML Engineering) | InMobi | Lucknow | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/inmobi/jobs/8073655"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Compute Foundations | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/40f2f959-20f8-40ca-8b8c-154b6774193a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Systems Software Engineer | REGENT | North Kingstown, Rhode Island, USA | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/REGENT/5cad0e4a-c190-4021-8c86-efd7e31d3740"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Operations Data Analyst | Fairlife | Webster, New York, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/fairlife/jobs/5239915007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agents (Foundation Agents) | Fieldguide | San Francisco, CA | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/fieldguide/ec60ae0f-7638-4859-b65a-6c8446fdd7db"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Platform | Vercel | Hybrid - San Francisco, New York City | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/vercel/jobs/6195280004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer III - Test | Voyager Technologies | Reno, NV or Folsom, CA | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/voyagertechnologiesinc/jobs/4407260009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-15 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied Scientist Intern | Ramp | New York, NY (HQ) | Not specified | ❌ No | 52% | <a href="https://jobs.ashbyhq.com/ramp/b39ceb08-a0a7-4f8b-a760-2fb88e209956"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Internal Applications | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8812137002?gh_jid=8812137002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| SecOps Data & Analytics Engineer - North Central region (Remote in the U.S.) | GuidePoint Security | Remote | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/guidepointsecurity/jobs/6192864004?gh_jid=6192864004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Winter 2027 Software Engineer Co-op | Anduril | Quincy, Massachusetts, United States | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5236563007?gh_jid=5236563007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Scientist, BioML | Lila Sciences | San Francisco, CA USA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4395729009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Code Quality | DoorDash | San Francisco, CA; Seattle, WA; New York, NY; Los Angeles, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8202736"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer-Engine-New Grad 2027 | SingleStore | United States | 0-2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/singlestore/jobs/8205427"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Mercor AI Safety Fund Grants | Mercor | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/mercor/1d59ce50-4207-4d95-b7fd-5a01e90b0897"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern- Helios- 2027 | SingleStore | United States | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/singlestore/jobs/8205514"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Home Design Experience | Higharc | Remote (New York City, NY) | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/Higharc/b962dd6e-2abf-43a6-b16c-e4a1c2268cc0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer-Helios-New Grad 2027 | SingleStore | United States | 0-2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/singlestore/jobs/8205389"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-14 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineering Intern - SWE/ML (Summer 2027) | AI Intern to the CEO | Boston, Massachusetts | Not specified | ❌ No | 44% | <a href="https://jobs.ashbyhq.com/cyvl/8bfc4116-b0bb-47f8-bca1-7069a37db328"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied Scientist – User Intelligence | InMobi | San Mateo, CA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/inmobi/jobs/8113312"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Applied AI | Cogent Security | San Francisco, CA | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/cogent-security/8762ddb1-fad6-40e0-90a9-c239d1cbdb17"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Intern (Summer 2027) - US | DoorDash | New York, NY; San Francisco, CA; Sunnyvale, CA; Los Angeles, CA; Seattle, WA | 2 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8171041"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer - Agents | Campfire | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/campfire/d7f80e1c-e92a-49df-8ac8-4be6179e5387"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Summer 2027) | Figma | San Francisco, CA • New York, NY | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/figma/jobs/6143238004?gh_jid=6143238004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Ads Integrity | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/596e543a-0ab9-471e-a1ff-40fd55c74fce"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Software Engineer | mthree | USA | 0-2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/mthreerecruitingportal/jobs/4713126006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Localization Systems Engineer | Glydways | Remote | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/glydways/jobs/5238232007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern- Engine-2027 | SingleStore | United States | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/singlestore/jobs/8154399"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Conversation Specialist - (Jizan) Saudi Arabic | RWS | Riyadh | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/rws/7b86e1c2-9e7e-49a1-9ad3-c0e9905dfb74"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-13 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Avionics Systems Engineer (Falcon & Dragon) | SpaceX | Hawthorne, CA | 1 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8805284002?gh_jid=8805284002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-12 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI/ML Research Intern | AfterQuery | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/AfterQuery/00cd591f-6894-4259-83b6-36c999351dde"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Engineer, Computer Vision & VLMs | Palona AI | New York, New York, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/6P5Jr6B2ZsmbAQQM6yVVw1/ai-research-engineer%2C-computer-vision-%26-vlms-in-new-york-at-palona-ai"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Engineer, Computer Vision & VLMs | Palona AI | Los Altos, California, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/jvoipNmFg5NioM7RkEKzej/ai-research-engineer%2C-computer-vision-%26-vlms-in-los-altos-at-palona-ai"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-11 · 7 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Science Intern, Algorithms (Summer 2027 - SF/NYC) | Lyft | New York, NY | Not specified | ✅ Yes | 41% | <a href="https://app.careerpuck.com/job-board/lyft/job/8796124002?gh_jid=8796124002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science Intern, Algorithms (Summer 2027 - SF/NYC) | Lyft | San Francisco, CA | Not specified | ✅ Yes | 41% | <a href="https://app.careerpuck.com/job-board/lyft/job/8767723002?gh_jid=8767723002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Applied Scientist | Garner Health | New York City, New York | Not specified | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/garnerhealth/jobs/6174213004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Application Platform | Tax Analysts | Falls Church, Virginia, United States | Not specified | ❌ No | 26% | <a href="https://jobs.workable.com/view/w3Hfxppk1ySBpScRYB7SoT/hybrid-software-engineer%2C-application-platform-in-falls-church-at-tax-analysts"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer, Ground Network Engineering (Gateway) | SpaceX | Redmond, WA | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8784022002?gh_jid=8784022002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer, AI for Chip Design | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/bd2b8228-bb0f-42e0-94bd-c853cdd56140"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Database Conversion (ETL) Programmer | National Information Solutions Cooperative (NISC) | Mandan, ND or Lake Saint Louis, MO | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/testnisc/jobs/8197995"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-10 · 13 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - WPF | CaseGuard | Arlington, VA | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/caseguard/jobs/5420553008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | TheIncLab | Tampa, Florida, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/769o7J6jDVAnvwRZZuYJgd/hybrid-software-engineer-ii-in-tampa-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | TheIncLab | Colorado Springs, Colorado, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/dqTbpeXY5qhSHM9Docs7Fu/hybrid-software-engineer-ii-in-colorado-springs-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | TheIncLab | McLean, Virginia, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/p1hcKLwVLoMt5Y6MnydJam/hybrid-software-engineer-ii-in-mclean-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | TheIncLab | Nashville, Tennessee, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/qT1bPqJHZA6ftzmu4zjjwW/hybrid-software-engineer-ii-in-nashville-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer III | TheIncLab | Colorado Springs, Colorado, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/c9faXPB1yuqmnPtrbeW8rb/hybrid-software-engineer-iii-in-colorado-springs-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer III | TheIncLab | Nashville, Tennessee, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/u5ZNmzkGBiatdqZeiitBm6/hybrid-software-engineer-iii-in-nashville-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer III | TheIncLab | McLean, Virginia, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/q7Mf9ZV7gWnaYpY3LoYK8W/hybrid-software-engineer-iii-in-mclean-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer III | TheIncLab | Tampa, Florida, United States | Not specified | ❌ No | 11% | <a href="https://jobs.workable.com/view/7ZND4vySfoydVTqbEujx8R/hybrid-software-engineer-iii-in-tampa-at-theinclab"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Product Support Specialist | Podium | Lehi, Utah | 1 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/podium81/jobs/8192812"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Avionics Systems Engineer (Starship) | SpaceX | Starbase, TX | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8739392002?gh_jid=8739392002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Networking (Dataplane) | Tailscale | Remote (United States) | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/tailscale/jobs/4732897005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Workforce Operations | Assembled | San Francisco, CA | 2 | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/assembledhq/e0088228-6ad8-4503-af4a-359469e72a28"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-09 · 10 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Distinguished Software Engineer, Systems Infrastructure - Storage | LinkedIn | Bellevue, WA, United States | Not specified | ✅ Yes | 4% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000148577089"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Distinguished Software Engineer, Systems Infrastructure - Storage | LinkedIn | Mountain View, CA, United States | Not specified | ✅ Yes | 4% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000148574747"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer Internship – LLM Data | Institute of Foundation Models | Abu Dhabi | Not specified | ❌ No | 48% | <a href="https://jobs.lever.co/ifm-us/08930bb0-7ea7-4ace-a453-2e4cff4a11dc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI Solutions | DataVisor | Mountain View, California, United States | 1 | ❌ No | 33% | <a href="https://apply.workable.com/j/5F7109B03C"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Engineer | Scott Logic | Bristol | Not specified | ❌ No | 30% | <a href="https://jobs.lever.co/scottlogic/46628ab4-a3ec-45e7-98a4-921cdd57a3ca"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist - Perception Verification and Validation | Zoox | Boston, MA | Not specified | ❌ No | 22% | <a href="https://jobs.lever.co/zoox/87877cf4-3ac8-45d5-90fb-2ef7f223c068"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI Solutions | DataVisor | Mountain View, California, United States | Not specified | ❌ No | 22% | <a href="https://jobs.workable.com/view/ooAokaoHEf3mZchbKcsk2G/hybrid-software-engineer%2C-ai-solutions-in-mountain-view-at-datavisor"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Enterprise AI Platform | Creatify | San Francisco Bay Area | 2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/embedding-vc/b49531ff-4850-4bab-8fbf-72a8ec299e60"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agent | Creatify | San Francisco Bay Area | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/embedding-vc/5d382f97-5444-45b6-b491-140e88d151a7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Engine Infrastructure | Roblox | San Mateo, CA, United States | Not specified | ❌ No | 15% | <a href="https://careers.roblox.com/jobs/8171506?gh_jid=8171506"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-08 · 6 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Summer 2027 - Data Scientist (New Grad) | ID.me | Mountain View, CA | 0-2 | ❌ No | 52% | <a href="https://job-boards.greenhouse.io/idmeuniversityrecruiting/jobs/7986505003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer Intern | Coinbase | Hybrid - San Francisco, CA | Not specified | ❌ No | 48% | <a href="https://www.coinbase.com/careers/positions/8175441?gh_jid=8175441"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer Intern | Coinbase | Hybrid - New York, NY | Not specified | ❌ No | 33% | <a href="https://www.coinbase.com/careers/positions/8175471?gh_jid=8175471"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Control Systems Software Engineer, Robotics | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/60573bf4-13ad-4933-aba7-729f428e9f69"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Pioneering Intelligence: Data Science Co-Op (Embedded Science Team) | Flagship Pioneering | Cambridge, MA USA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/fspco-op012325/jobs/8783960002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI for Chip Design | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/56d541d3-02b5-44d8-b40b-4df72cdd0405"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-07 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Application Software Engineer, Internal Systems | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8785507002?gh_jid=8785507002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-06 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer (CPD) - Winter Intern | Rubrik | Bangalore | Not specified | ❌ No | 15% | <a href="https://www.rubrik.com/company/careers/departments/job.8166537?gh_jid=8166537"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-05 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Software Engineer | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8784864002?gh_jid=8784864002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Flight Software | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8784863002?gh_jid=8784863002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Host Assurance | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/0b9e565a-ae5f-40fc-8350-b59f71f76df1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer: Factory Team | Rogo | New York City | 2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/Rogo/cb7ea008-687b-4689-a185-1df249e5e939"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Analytics Engineer | Aleph | Americas | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/aleph/a0c00505-eb26-4f61-ab30-062ff38cfef4"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-04 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Associate Software Engineer | Garner Health | New York City, New York | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/garnerhealth/jobs/6174210004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Entry-Level (Graduation Date: Fall 2026-Summer 2027) - US | DoorDash | Los Angeles, CA; New York, NY; San Francisco, CA; Sunnyvale, CA; Seattle, WA | 0-2 | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8163709"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist – World Modeling, Data | Institute of Foundation Models | Sunnyvale, CA | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/ifm-us/de4b2f67-785f-4181-a43e-634ba4b32f21"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Leland | Leland HQ - Lehi, UT | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/leland/b447fec5-42cd-48b2-aed3-8d62c777019c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-03 · 8 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Research Scientist, New Grad – Agents & Reinforcement Learning | Snowflake | US-WA-Bellevue | 0-2 | ✅ Yes | 30% | <a href="https://jobs.ashbyhq.com/snowflake/1bad12df-f443-426f-9d09-e96fc780d698"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Autonomy Engineer Intern, Computer Vision / Deep Learning, 2027 | Skydio | San Mateo, California, United States | Not specified | ❌ No | 33% | <a href="https://jobs.ashbyhq.com/skydio/ae4a6f7d-a240-4fa2-8c8e-04cc906e4ef9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Product Explorations | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/4d1ede8c-3d4c-4503-8408-81e4b68c5c91"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Growth | Chime Financial | San Francisco, CA, USA | 2 | ❌ No | 19% | <a href="https://boards.greenhouse.io/chime/jobs/8782503002?gh_jid=8782503002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer, Growth Engineering | Cloudflare | Hybrid | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8175620?gh_jid=8175620"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Threat Intelligence Platform Engineer | Coinbase | Remote - USA | 2 | ❌ No | 19% | <a href="https://www.coinbase.com/careers/positions/8177619?gh_jid=8177619"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Data Analysis | Cultivarium | San Francisco, CA | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/convergentresearch/42d50bb1-6bf8-40fd-9e3b-e99f2c7d3cb3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Wallets | Rain | Remote | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/rain/6393bceb-88cf-4806-a51c-401be580c59e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-02 · 8 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Scientist II | Crunchyroll | Los Angeles, California, United States; San Francisco, CA, United States | 2 | ❌ No | 41% | <a href="https://boards.greenhouse.io/crunchyroll/jobs/8168309?gh_jid=8168309"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist II - Big Data R&D, Identity Graph & Deceased Monitoring | Socure | Hybrid - San Francisco, CA | 2 | ❌ No | 37% | <a href="https://jobs.ashbyhq.com/socure/5ee37ea6-a36a-472c-90a9-73067f6d6dac"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Scientist, AI/ML — Antibody Developability | Ginkgo Bioworks | California, United States | Not specified | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/ginkgobioworks/jobs/5228742007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI-Driven 4G PHY SW Engineer | Parallel Wireless | Kfar Saba | 2 | ❌ No | 22% | <a href="https://jobs.lever.co/parallelwireless/eea71a03-fc42-4a29-a9a7-7cf6f3fb1afd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science/ Data Engineer Intern | Hadrian | Los Angeles, CA | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/hadrian-automation/f718bcfe-3f5b-4682-a294-697499caf813"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| 2027 Early Career Flight Software Engineer | Anduril | Costa Mesa, California, United States | 0-2 | ❌ No | 19% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5228868007?gh_jid=5228868007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cybersecurity Software Engineer - New Grad (2027) | Applied Intuition | Sunnyvale | 1 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/applied/a561fff8-aa38-4a5d-8b29-66c191f7328e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | Hadrian | Los Angeles, CA | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/hadrian-automation/2b0423c6-947d-4226-8d23-90743bd5e63e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-09-01 · 2 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| ML Infra Engineer, Modeling | Physical Intelligence | San Francisco | Not specified | ✅ Yes | 22% | <a href="https://jobs.ashbyhq.com/physicalintelligence/96bf6ea8-fb8d-4a76-bec7-878a8c224cea"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Fellow in Residence, AI Center | Schmidt Sciences | New York, NY | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/schmidt-entities/6bef9879-f540-475e-ad26-5254fa4e1ad7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-31 · 15 roles · 6 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Summer 2027 Intern - Software Engineer | Salesforce | California - San Francisco; California - Palo Alto; New York - New York; Washington - Seattle; Massachusetts - Burlington; Washington - Bellevue; Georgia - Atlanta; Indiana - Indianapolis | Not specified | ✅ Yes | 22% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---Software-Engineer_JR340771"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Intern | Stripe | Bucharest | 1 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8130807"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Intern (Summer) | Stripe | San Francisco, Seattle, New York City | 1 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8128745"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, New Grad | Stripe | Bucharest | 0-2 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8130922"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, New Grad | Stripe | San Francisco, Seattle, New York | 0-2 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8128744"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, New Grad - Frontend | Stripe | Barcelona | 0-2 | ✅ Yes | 7% | <a href="https://stripe.com/jobs/search?gh_jid=8130927"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Product | Prelim | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/prelim/bf4c1a5d-32d5-4f3b-b1d2-42a3e1fd7409"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| (SPRING) Data Scientist Intern - PhD | Integra FEC | Austin, Texas | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/integra/jobs/5406092008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| (SUMMER) Data Scientist Intern - PhD | Integra FEC | Austin, Texas | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/integra/jobs/5406094008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer | Mariana Minerals | San Francisco HQ | 1.5 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/marianaminerals/eebc7048-02a3-42ba-80b7-04b8a997e50a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Mission Software Engineer - Undersea Reconnaissance & Strike | Anduril | Boston, Massachusetts, United States; Quincy, Massachusetts, United States | Not specified | ❌ No | 19% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5226471007?gh_jid=5226471007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| (SPRING) Data Analyst Intern | Integra FEC | Austin, Texas | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/integra/jobs/5406100008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| (SUMMER) Data Analyst Intern | Integra FEC | Austin, Texas | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/integra/jobs/5406109008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - IAM | Rubrik | Pune | Not specified | ❌ No | 15% | <a href="https://www.rubrik.com/company/careers/departments/job.7956918?gh_jid=7956918"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Junior Cloud Engineer | City of Philadelphia | Philadelphia, PA, United States | 0-2 | ❌ No | 11% | <a href="https://jobs.smartrecruiters.com/CityofPhiladelphia/744000146469759"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-30 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Engineer, Employee Experience | SpaceX | Palo Alto, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8763492002?gh_jid=8763492002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Developer Systems | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8763489002?gh_jid=8763489002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8763487002?gh_jid=8763487002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Application Software | SpaceX | Memphis, TN | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8763491002?gh_jid=8763491002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-29 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer | Arini | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/arini/b6c08d01-aace-485d-a334-adac80673175"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-28 · 6 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer | Neighbor | Lehi, UT | 2 | ❌ No | 22% | <a href="https://jobs.lever.co/neighbor/3c27afec-628f-4305-9519-9b525035e3f0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Tooling and Development Infrastructure | HP IQ | San Francisco, CA | 1 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/hpiq/jobs/6173700004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Autonomy Software Engineer | Hermeus | Los Angeles, CA | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/hermeus/4b1f62d7-4a70-4d79-b83d-f8a6cae6ccaa"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Intern | Exa Labs | San Francisco, California | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/exa/a9e01521-66f1-481b-89da-ec01d4620f16"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Video Streaming | Nuro | Mountain View, California (HQ) | 2 | ❌ No | 7% | <a href="https://nuro.ai/careersitem?gh_jid=8164473"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Biosecurity & AI Safety Investigator | 10a Labs | Remote | Not specified | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/10alabs/jobs/4387699009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-27 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Scientist — Large Multimodal Models (Post-Training) | Iambic Therapeutics | Boston Office | Not specified | ❌ No | 37% | <a href="https://jobs.ashbyhq.com/iambic-therapeutics/50be2fab-54c1-4310-8cec-3fe6123b8a8f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer | Arize AI | Remote (San Francisco) | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/arizeai/jobs/6128122004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer, OS/Platform (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8752935002?gh_jid=8752935002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| OS/Platform Software Engineer (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8752620002?gh_jid=8752620002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, FL | Cloudflare | Hybrid | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8158920?gh_jid=8158920"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Rulesets | Cloudflare | Hybrid | Not specified | ❌ No | 11% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8159348?gh_jid=8159348"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - MeritFirst | 8VC | Austin, TX | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/8vc/1625aeeb-f518-4f16-81cb-a42c25ef1014"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, CDN (Starlink) | SpaceX | Hawthorne, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8756159002?gh_jid=8756159002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Sensor Platform | Nuro | Mountain View, California (HQ) | 2 | ❌ No | 7% | <a href="https://nuro.ai/careersitem?gh_jid=8163179"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Factory Infrastructure Engineer | Freeform | Los Angeles, CA (On-site) | 2 | ❌ No | 4% | <a href="https://job-boards.greenhouse.io/freeformfuturecorp/jobs/7979541003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Partner, AI Resilience | Cultivarium | New York, NY or Remote U.S. | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/convergentresearch/801342e0-5446-4520-b084-04590fc26d3d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-26 · 11 roles · 2 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Scientist - Salesforce AI Research | Salesforce | California - Palo Alto; California - San Francisco | Not specified | ✅ Yes | 44% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/External_Career_Site/job/California---Palo-Alto/Research-Scientist---Salesforce-AI-Research_JR214107-1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist - Salesforce AI Research | Salesforce | California - Palo Alto; California - San Francisco | Not specified | ✅ Yes | 44% | <a href="https://salesforce.wd12.myworkdayjobs.com/en-US/Salesforce_Research/job/California---Palo-Alto/Research-Scientist---Salesforce-AI-Research_JR214107"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform Engineer - Commercial Services Tools | Veeva | Hungary - Budapest | 2 | ❌ No | 33% | <a href="https://jobs.lever.co/veeva/c45c0a16-1a90-453f-a27c-9baeb352594e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform Engineer - Commercial Services Tools | Veeva | Massachusetts - Boston | 2 | ❌ No | 33% | <a href="https://jobs.lever.co/veeva/47279623-8cbf-42f9-8f41-461c25af2edf"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Research Scientist, Evaluations | Scale AI | San Francisco, CA; Seattle, WA; New York, NY | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/scaleai/jobs/4728014005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (AI-Native) — Fall 2026 | Kognitos | San Jose - HQ | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/Kognitos/a3c5bd4c-f6fb-4eb0-b943-e0e1a1d878c5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Backend Engineer, Agent Tools | TRM Labs | United States | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/trm-labs/1eff4d33-7cf1-4682-a548-dcc4abd913f3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer (Early Career) | Creatify | San Francisco Bay Area | 0-2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/embedding-vc/5c8433ea-c7e6-4350-bbd5-2889e7fdb2b1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Embedded Software (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8752598002?gh_jid=8752598002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Flight Software (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8752581002?gh_jid=8752581002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agent Harness | Sim | San Francisco | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/sim/8bb8c0ec-babf-4923-ae78-7e35bee2cca6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-25 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Software Engineer, Data Platform (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 30% | <a href="https://boards.greenhouse.io/spacex/jobs/8746439002?gh_jid=8746439002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Software Engineer (College Grad 2027) | Solace Health | Redwood City, CA | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/Solace/db008474-d93e-41a7-939e-8d5825eb0d0f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Infrastructure | Rainmaker | El Segundo, CA | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/make-rain/91bdb036-ae7d-47e4-828b-fb7761665226"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Vehicle Fluid Systems Engineer II | Relativity Space | Long Beach, California, United States | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/relativity/jobs/8734508002?gh_jid=8734508002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-24 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Software Engineer, Internal Systems | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8741940002?gh_jid=8741940002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Model Runtime | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/ec317080-e2d2-4a73-93e6-e0a9ae6fdf96"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI accelerator Runtime | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/9248eab6-74e0-4940-98eb-ca09b17da532"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quantum Software Engineer - Quantum Error Correction (QEC) | Infleqtion | Chicago, Illinois, United States | Not specified | ❌ No | 7% | <a href="https://jobs.workable.com/view/xm6nyapWiwk2rNDTSjaSzX/hybrid-quantum-software-engineer---quantum-error-correction-(qec)-in-chicago-at-infleqtion"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist II, Gene R&D | GenScript | Piscataway, New Jersey, United States | 2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/genscript/jobs/5220200007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-22 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Scientist - Humanoid Robotics | Applied Intuition | Sunnyvale | 1 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/applied/4cd7cf1d-717c-4887-93b4-520a40a906b1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Founding Engineer - LLM Infra & Platform | Pax Historia | San Francisco | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/pax-historia/50aaa303-32cd-422f-9ef6-f3ffa278e411"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-21 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Founding Research Scientist, Robot Learning | Galactic Resource Advancement Mechanism Technologies Corporation | San Francisco Bay Area, California, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/gram/jobs/4377777009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Fullstack (App Experience) | Affirm | Remote US | 1.5 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/affirm/jobs/7819445003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist | Tessera Labs | San Jose Office (HQ) | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/tessera-labs/311051b8-2af1-4f80-ad5b-be2b854305d7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Layla AI - Talent Community (Expedia Group) | Expedia Group | Washington - Seattle Campus; Austin Domain 11 - HomeAway; USA - California - San Jose; USA - California - San Francisco | Not specified | ❌ No | 7% | <a href="https://expedia.wd108.myworkdayjobs.com/en-US/private/job/Washington---Seattle-Campus/Layla-AI---Talent-Community--Expedia-Group-_R-108990"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-20 · 6 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Distinguished Software Engineer, Data Infrastructure | LinkedIn | Mountain View, CA, United States | Not specified | ✅ Yes | 4% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000144601013"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Enterprise Systems | General Matter | Los Angeles, CA | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/generalmatter/jobs/5389914008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer | Magic Patterns | San Francisco | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/magicpatterns/7e40dad3-f890-4a25-8f2d-eeea534cc01d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality control specialist for AI/ ML with Czech language | TSMG | Remote in Czech Republic | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/e4696011-f372-4d3f-8fac-f3e25a7c42b7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality control specialist for AI/ ML with Hungarian language | TSMG | Remote in Hungary | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/ce52135f-6dca-438e-b16f-6fc35bcaa57f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Quality control specialist for AI/ ML with Khmer language | TSMG | Remote in Cambodia | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/tsmg/7902bb4c-0be2-412f-8d55-987cc3fb5503"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-19 · 8 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer (Application Software) | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8731256002?gh_jid=8731256002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | Sezzle | Peru | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/sezzle/jobs/7906408003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Inference (AI Data Engineering) | SpaceX | Palo Alto, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8717350002?gh_jid=8717350002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Science Intern | Mercor | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/mercor/11516609-e54b-4087-87c2-e84a8bafbb5a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Data Scientist | Fuse Energy | San Leandro, California | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/Fuse/7f0dec30-a531-4b55-aa06-0927359eb80d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Backend, Rust) | N1 | New York City | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/n1/afe7deb5-9cfd-4926-bcb4-058d418592a6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (New Grad Summer 2027) | Freeform | Los Angeles, CA (On-site) | 0-2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/freeformfuturecorp/jobs/7895902003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cryogenic Systems Engineer | Fuse Energy | San Leandro, California | 2 | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/Fuse/bac78943-8667-4650-a193-0005cd7841f5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-18 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Software Engineer I | Relativity Space | Long Beach, California, United States | 1 | ❌ No | 26% | <a href="https://boards.greenhouse.io/relativity/jobs/8726261002?gh_jid=8726261002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8726545002?gh_jid=8726545002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Security Software Engineer (Starlink) | SpaceX | Bastrop, TX | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8719865002?gh_jid=8719865002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Security Software Engineer (Starlink) | SpaceX | Hawthorne, CA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8719860002?gh_jid=8719860002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Security Software Engineer (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8719854002?gh_jid=8719854002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Plugin Developer Platform | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/71838fdf-4476-490c-81b6-4bf0746f6774"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Front End Engineer, Marketing | Anthropic | San Francisco, CA \| New York City, NY | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5386971008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Application Engineer (Contractor role) | Ema | San Francisco Bay Area | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/ema/ab094389-25ec-417b-b646-06969d166d06"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Integration & Test Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8727656002?gh_jid=8727656002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Thermal Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | 1 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8728358002?gh_jid=8728358002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Automation and Controls Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | 1 | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8727884002?gh_jid=8727884002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-17 · 4 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Engineer, Enterprise & Ecosystem | Stripe | N/A | 2 | ✅ Yes | 15% | <a href="https://stripe.com/jobs/search?gh_jid=8118929"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Associate Research Scientist, Real World Evidence | Precision AQ | Remote, United States | 2 | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/precisionaq/jobs/6128944004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Novig | New York | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/novig/ff741902-a4e7-4d91-8d1d-e6d7af599043"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Customer Relationship Executive - Microsoft Cloud, Data & AI | MCA Connect | Remote | Not specified | ❌ No | 11% | <a href="https://jobs.lever.co/mcaconnect/df3ece03-cf3c-4429-bed4-dfd3462d719f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-16 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Scientist, All-Optical Investigation of Rodent Cognition | Astera | Alameda | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/astera/600f1aad-2c27-4b82-bf6c-c171713bcd22"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-15 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Platform Engineer Intern / Co-op | Dedalus Labs | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/dedalus-labs/fab1accf-2b21-453b-869f-a08759fa605c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-14 · 10 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Engineer (Application Software) | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8710146002?gh_jid=8710146002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Measurement Data Scientist | AppLovin | Palo Alto, CA | Not specified | ❌ No | 26% | <a href="https://boards.greenhouse.io/applovin/jobs/4705264006?gh_jid=4705264006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Applied AI | Clay | New York | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/claylabs/5e07db20-d96a-4dff-b7d3-3bf1cdde6fc1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern (Summer 2027) | Notion | San Francisco, California | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/notion/3fba1c39-c5cb-47d7-9ad2-1cec4d7e9d0c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, New Grad (Dec 2026) | Notion | San Francisco, California | 0-2 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/notion/e32799d2-8ef8-4803-8189-c72514afa816"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Satellite On-Orbit Operations Software Engineer (Starlink) | SpaceX | Redmond, WA | 1 | ❌ No | 19% | <a href="https://boards.greenhouse.io/spacex/jobs/8706537002?gh_jid=8706537002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Compute Infrastructure | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/ca300a6d-a2a7-4580-aad7-323fbdfee7b1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Cyber Safeguards | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/f430a2e7-78a8-40bc-8501-b7ff191ecad6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Waggoner Financial | Lansing, Michigan, United States | Not specified | ❌ No | 15% | <a href="https://jobs.workable.com/view/4qZjDYxtfzSg36phSdwzxj/software-engineer-in-lansing-at-waggoner-financial"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer I, Payments | Twitch | San Francisco, CA | 1 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/twitch/jobs/8700578002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-13 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied Scientist III | Garner Health | New York City, New York | 2 | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/garnerhealth/jobs/6141361004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Manufacturing Systems | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8703540002?gh_jid=8703540002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Query Engine | zaimler | San Mateo, CA | Not specified | ❌ No | 15% | <a href="https://jobs.lever.co/zaimler/28868c70-2d24-4446-9d9f-fa89f0649b02"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-12 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Engineer (Application Software) | SpaceX | Redmond, WA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8701392002?gh_jid=8701392002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Performance Engineer | Applied Intuition | Sunnyvale | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/applied/23c60c30-8329-443a-8297-73cfc529c103"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer | AI Fund | Mountain View, CA | Not specified | ❌ No | 19% | <a href="https://jobs.lever.co/AIFund/66fcdfdb-3bed-4ada-9537-6cc5e3908927"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI-Native Electrical Engineer, PCB Design | Neros Technologies | Torrance, California, United States | Not specified | ❌ No | 15% | <a href="https://www.neros.tech/role?gh_jid=5209589007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Frontend Engineer, AI Observability & Evals Platform | LangChain | San Francisco, CA | 2 | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/langchain/f7de4819-e7aa-4dfb-9acd-8b81ad8caf2c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-11 · 11 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Application Software Engineer | SpaceX | Redmond, WA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8696154002?gh_jid=8696154002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | Valon | New York | 1 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/Valon/2de94485-130f-4f93-abe7-c21d70401b0b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Continuous Delivery | Baseten | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/baseten/fb886b59-fdc3-4315-a9b3-c49808bcd2ce"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Testing Frameworks | Baseten | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/baseten/78028a72-2431-4373-aaec-d6e2c9a1cc7d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Infrastructure Operations, Demand Planning | Anthropic | San Francisco, CA \| New York City, NY | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5382750008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Product Management Intern | OpusClip | Mountain View | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/opusclip/501d374d-7d4f-4889-bc53-0a1fd16253ea"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Flight Software Infrastructure Engineer (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8692260002?gh_jid=8692260002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Platform Engineer, Flight Software (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8692268002?gh_jid=8692268002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Infrastructure Engineer, Flight Software (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8692270002?gh_jid=8692270002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Manufacturing Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8697063002?gh_jid=8697063002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Nox Metals | Detroit | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/nox-metals/ad5ed9b3-b4d3-447c-ad97-7573fef883ae"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-10 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - Observability | Baseten | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/baseten/3e925ab1-2089-4a79-989e-50479b546eda"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Product Infrastructure | Notion | San Francisco, California | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/notion/ca74504a-9b91-4ce3-b0df-97919b46e749"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-07 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer II, Quality Engineering | TeleTracking | Pittsburgh, PA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/teletrackingtechnologiesinc/jobs/5378469008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (New Grad December 2026) | Freeform | Los Angeles, CA (On-site) | 0-2 | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/freeformfuturecorp/jobs/7826634003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-06 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer, ML Infrastructure | Cognition | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/cognition/b6f96827-ce14-44f4-98fa-b1b8640858b6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Infrastructure | Cognition | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/cognition/13fdacf7-b4dc-4b9a-ac43-addc87de79ec"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer - Body Systems | Zoox | Foster City, CA | 1 | ❌ No | 15% | <a href="https://jobs.lever.co/zoox/46c23963-2be1-4037-8f1a-ce87bdccde6d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-05 · 9 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Vulnerability Management | Stripe | US - Remote | 2 | ✅ Yes | 11% | <a href="https://stripe.com/jobs/search?gh_jid=8089353"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| [2027] Software Engineer, Early Career | Roblox | San Mateo, CA, United States | 0-2 | ❌ No | 26% | <a href="https://careers.roblox.com/jobs/8072244?gh_jid=8072244"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8675909002?gh_jid=8675909002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Engineer (Application Software) | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8681166002?gh_jid=8681166002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Internal Systems | SpaceX | Memphis, TN | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8686286002?gh_jid=8686286002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Entry-Level | Muon Space | San Jose, CA | 0-2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/muonspace/jobs/5204498007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Strategic Projects | Tailscale | Remote (United States) | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/tailscale/jobs/4721714005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Engineer / Research Scientist / AI Systems Engineer, RSI | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/7243bdb7-7f75-4dff-a10f-18bd7296f632"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Networking & Linux Systems | Avride | Austin, Texas | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/avride/jobs/4354179009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-04 · 6 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - Developer Tooling | Applied Intuition | Stuttgart | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/applied/3f40814e-0b1d-414a-a62b-5c7288223a4e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | Mercor | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/mercor/de3025e5-10ca-4d55-b688-eff0e647ac8d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | The Trade Desk | Bellevue | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/thetradedesk/jobs/5202717007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Product Specialist | Simulmedia | New York, New York | 2 | ❌ No | 11% | <a href="https://jobs.lever.co/simulmedia/774e8abb-48b9-4f6a-a6b5-359234afcbba"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GNC Engineer - Embedded Controls, AI Satellites (Starmind) | SpaceX | Bastrop, TX | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8677846002?gh_jid=8677846002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8676015002?gh_jid=8676015002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-03 · 10 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Machine Learning Engineer, Assistant Quality | Glean | San Francisco, CA | 2 | ❌ No | 37% | <a href="https://job-boards.greenhouse.io/gleanwork/jobs/4711484005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Engineer (Application Software) | SpaceX | Palo Alto, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8675232002?gh_jid=8675232002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Scientist, Pretraining | Profluent | Emeryville, California, United States; Hybrid (2-3 days on-site) | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/profluent/jobs/5375801008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Backend (C/C++) | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8672397002?gh_jid=8672397002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer, Platform | Brain Co. | San Francisco Bay Area | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/brainco/936df0bf-e4dc-46bb-bb48-b1efcc3cce80"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Engineer | Cogent Security | San Francisco, CA | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/cogent-security/d0b45843-f1d7-4711-8e0d-9cd180d336d7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Research Scientist | Cogent Security | San Francisco, CA | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/cogent-security/ce972e7a-d724-46a5-873c-9b2ba8397bb8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer, Applied AI | Paradigm | San Francisco, CA | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/Paradigm/c18c1fb4-9ad7-4657-8366-bc0f5078d3ca"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Product Engineer, Applied AI | Paradigm | San Francisco, CA | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/Paradigm/b85b9094-2467-4f49-9a36-ca93da34a3f5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Fluid Systems Engineer, Solar Cell Factory (Starlink) | SpaceX | Bastrop, TX | 2 | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8672670002?gh_jid=8672670002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-08-02 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer Intern - AI Systems | Yotta Labs | United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/yotta/09821a51-fbe6-42a7-a566-0d2b5d40fae3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-31 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer (Safety & Certification Tooling) | Glydways | Remote | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/glydways/jobs/5200159007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Resident | Ema | San Francisco Bay Area | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/ema/0b289403-c2a2-4544-b244-5e9e042af883"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Platform Engineer | Supabase | Remote, Global | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/supabase/3b5d54ca-741b-45ac-bd3f-31605a0d3541"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-30 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI Engineer | LiteLLM | San Francisco | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/litellm/6e025e39-6f8a-46bd-91f7-8784d1f5076b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer | VAST | Long Beach, California, United States | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/vast/jobs/4701302006?gh_jid=4701302006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-29 · 10 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Software Engineer, Data (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 30% | <a href="https://boards.greenhouse.io/spacex/jobs/8656465002?gh_jid=8656465002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Data (Starlink) | SpaceX | Hawthorne, CA | 2 | ❌ No | 30% | <a href="https://boards.greenhouse.io/spacex/jobs/8631217002?gh_jid=8631217002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer - Behavior and Planning | Applied Intuition | Sunnyvale | 2 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/applied/129325ce-77e6-4d2a-a24a-6726acb53749"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II, Backend | Tinder | Los Angeles, California | 2 | ❌ No | 22% | <a href="https://jobs.lever.co/matchgroup/990882fc-4d03-4a49-b16c-4af72b8a2094"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Enterprise Verticals | OpenAI | San Francisco | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/openai/3229b152-015f-49ad-9921-9c9de95570c8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Cloudflare Network Interconnect | Cloudflare | Hybrid | Not specified | ❌ No | 15% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8088751?gh_jid=8088751"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Telemetry (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8656526002?gh_jid=8656526002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Telemetry (Starlink) | SpaceX | Hawthorne, CA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8631930002?gh_jid=8631930002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, CDN (Starlink) | SpaceX | Palo Alto, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8656579002?gh_jid=8656579002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, CDN (Starlink) | SpaceX | Redmond, WA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8632172002?gh_jid=8632172002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-28 · 6 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - Database Engineering | Snowflake | US-CA-Menlo Park | 2 | ✅ Yes | 15% | <a href="https://jobs.ashbyhq.com/snowflake/db1375f0-ea5d-404a-b640-259f94dbc995"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Computational Condensed Matter Physics | Lila Sciences | Cambridge, MA USA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/lilasciences/jobs/4324886009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Forward Deployed, AI Solutions | Ramp | New York, NY (HQ) | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/ramp/b614563f-3ce6-4dca-b5ba-0e5a6c8bda27"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Ray Core | Anyscale | Bengaluru, Karnataka | 2 | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/anyscale/8b29c5e5-d56f-4c52-8887-a6a1827cf042"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| ML Research Intern | Modal | New York | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/modal/38888294-6bc7-4dab-b072-6d0f0c2ed79a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Applied AI / Product | Creatify | San Francisco Bay Area | Not specified | ❌ No | 7% | <a href="https://jobs.ashbyhq.com/embedding-vc/4b7b35d9-6a2c-43a2-8c36-2bf6974e3b0f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-27 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Algorithm Engineer, Deep Learning & Vision (New Grad) | Bot Auto | Houston, TX | 0-2 | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/botauto/jobs/5371947008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer, Advertising Agents (New Grad) | NewsBreak | Mountain View, California, United States | 0-2 | ❌ No | 33% | <a href="https://job-boards.greenhouse.io/newsbreak/jobs/4700278006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer II | The Trade Desk | San Jose | Not specified | ❌ No | 30% | <a href="https://job-boards.greenhouse.io/thetradedesk/jobs/5196829007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer - Data Aquisition (systems) | OpenAI | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/openai/70aaaafa-fe2f-4409-9a72-c0faf50d7d01"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics Software Engineer | ALTEN Technology | North Reading, MA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/altentechnologyusa/jobs/5197168007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-25 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, VCU (Vehicle Control Unit) | Bot Auto | Houston, TX | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/botauto/jobs/5370716008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-24 · 5 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Post-Doctoral AI Researcher (2 year Fixed-Term) | Snowflake | US-WA-Bellevue | 2 | ✅ Yes | 33% | <a href="https://jobs.ashbyhq.com/snowflake/c392f794-c8f9-42f9-baf1-75eb27c56574"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Full Stack Software Engineer, Application Software | SpaceX | Memphis, TN | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8648213002?gh_jid=8648213002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist - 3D Vision and Generation, Self-Driving | Applied Intuition | Sunnyvale | 1 | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/applied/5f15c171-ae5a-496b-a8eb-c6a351d55b6b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cloud Systems Engineer II | Take Two | Austin, Texas, United States | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/taketwo/jobs/8075054"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Scientific Software Engineer - Developer Experience | QuEra Computing | Boston, MA, USA | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/queracomputinginc/jobs/5369462008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-23 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| AI & Tech Internship Program (Software, Product, Ops, GTM) | Wing Assistant | Shenzhen | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/getwingapp/7cca4ddf-6fbd-4789-bdbb-eb472eeaaf7c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI & Tech Internship Program (Software, Product, Ops, GTM) | Wing Assistant | Shanghai | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/getwingapp/98e9d5d7-cfe4-4646-8a1d-19589148b7b0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI & Tech Internship Program (Software, Product, Ops, GTM) | Wing Assistant | Beijing | Not specified | ❌ No | 26% | <a href="https://jobs.lever.co/getwingapp/6280db51-b402-4c94-8b10-90875af8c0c3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-22 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer - Platform & Application | Boson Ai | Santa Clara HQ | 2 | ❌ No | 30% | <a href="https://jobs.lever.co/bosonai/2b520a0f-556a-4dc2-a5a7-d8845a921335"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer | SpaceX | Cape Canaveral, FL | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8643772002?gh_jid=8643772002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Physical Infrastructure Engineer (On-premise) | Waabi | San Francisco, CA | 2 | ❌ No | 15% | <a href="https://jobs.lever.co/waabi/933f2e35-ffaf-41db-b836-56de0323f519"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Materials Engineer, AI Satellites (Starmind) | SpaceX | Bastrop, TX | Not specified | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8645074002?gh_jid=8645074002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-21 · 9 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Distinguished Software Engineer, Systems Infrastructure - Compute, Deployment, Infrastructure as Code (IaC) | LinkedIn | Bellevue, WA, United States | Not specified | ✅ Yes | 4% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000138942179"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Infrastructure Engineer, Safeguards Research | Anthropic | San Francisco, CA \| New York City, NY | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5364804008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Edge | Kargo | Locations: San Francisco | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/kargo/jobs/6120133004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Auctor | New York | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/auctor/45cd780b-30bd-4887-b1e8-0b4858aa8e63"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (Starfall) | SpaceX | Hawthorne, CA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/spacex/jobs/8642274002?gh_jid=8642274002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Compute Foundations Systems | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/770d5c3f-4e72-4b49-aec4-d444e8ad7a64"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer (C++ Systems) | Thunder Compute | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/thundercompute/2efae53b-817c-43e7-9da3-72694813f608"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Environmental Engineer (AI Supercomputer) | SpaceX | Memphis, TN | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8639498002?gh_jid=8639498002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| GTM - AI | Kalshi | Remote | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/kalshi/d1c3d4eb-dfa2-4973-a975-2b91430576f9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-20 · 4 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Distinguished Software Engineer, Systems Infrastructure - Compute, Deployment, Infrastructure as Code (IaC) | LinkedIn | Mountain View, CA, United States | Not specified | ✅ Yes | 4% | <a href="https://jobs.smartrecruiters.com/LinkedIn3/744000138714799"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Graduate Leadership Program - AI & Software Engineering (June Start) | PMG | Dallas, Texas | 0-2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/pmg/jobs/8587038002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI/SWE Intern | Bild AI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/bild-ai/b333f0f7-0ca6-4509-8697-9303396b5364"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Graduate Leadership Program - Data Analytics (June Start) | PMG | Dallas, Texas | 0-2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/pmg/jobs/8587036002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-18 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Full Stack Software Engineer (Application Software) | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8639573002?gh_jid=8639573002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-17 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Controls (C++) | Kodiak Robotics | Mountain View, CA | 2 | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/kodiak/jobs/4312761009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Platform / Infrastructure (Starlink) | SpaceX | Palo Alto, CA | 1 | ❌ No | 19% | <a href="https://boards.greenhouse.io/spacex/jobs/8632322002?gh_jid=8632322002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| IT Systems Engineer | Rocket Lab USA | Auckland, NZ | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/rocketlab/jobs/7790865003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Text Validation Specialist (Czech language) | TSMG | Remote in Czech Republic | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/b7994b19-2f2c-48b8-80ff-f6b83f91c684"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Text Validation Specialist (Hungarian language) | TSMG | Remote in Hungary | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/36445b51-f38e-4de1-b72e-999c6cf6f019"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-16 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Test Infrastructure (C/C++) | SpaceX | Hawthorne, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8637049002?gh_jid=8637049002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist, Life Sciences (Computational) | Anthropic | San Francisco, CA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5357739008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-15 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Science Coach | Leland | Remote - USA | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/leland/ce339c97-5d8d-44c5-9fd3-93ad205f541d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Privacy Engineering | OpenAI | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/openai/07153f7c-7e8b-4283-a879-cb07a224e083"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Site Reliability Engineer (Raptor) | SpaceX | Hawthorne, CA | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8633999002?gh_jid=8633999002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-14 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Engineer | Jane Street | New York, New York, United States | Not specified | ❌ No | 19% | <a href="https://www.janestreet.com/join-jane-street/apply/8631973002?gh_jid=8631973002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer IV - Test | Voyager Technologies | Reno, NV or Folsom, CA | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/voyagertechnologiesinc/jobs/4312842009"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-13 · 4 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Application Software Engineer, Spaceport Experience | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8632106002?gh_jid=8632106002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer Intern | Serval | San Francisco | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/Serval/d7fb089c-db8a-4877-a5f3-73a09e67f54b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Development Engineer in Test Contractor (SDET Contractor) | Sony Interactive Entertainment | United States, San Mateo, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/sonyinteractiveentertainmentglobal/jobs/6015203004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Circleback | San Francisco | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/circleback/15698987-4a0b-421b-acb5-d170a0aca5c5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-10 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Infrastructure | Chime Financial | Chicago, IL, USA; New York, NY, USA; San Francisco, CA, USA | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/chime/jobs/8616359002?gh_jid=8616359002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Fullstack Engineer | Circleback | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/circleback/a0faa39a-affa-45bb-977b-25f9bd9405c8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| RF Software Engineer (Starlink) | SpaceX | Bastrop, TX | 1 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8624761002?gh_jid=8624761002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-09 · 7 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, ChatGPT Shopping | OpenAI | San Francisco | Not specified | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/openai/ca54cd23-2bcc-4327-bcb6-46d81ed414a8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Cloud Platform Engineer | Sonar | Austin | 1 | ❌ No | 15% | <a href="https://jobs.lever.co/sonarsource/2af7d7de-0c0d-4178-a538-8989e24f37c8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Finance & AI Automation Intern | Faraday Future | El Segundo, California, United States | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/faradayfuture/jobs/7799326003"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics Software Engineer, Motion Planning | Path Robotics | Columbus, Ohio | 2 | ❌ No | 15% | <a href="https://boards.greenhouse.io/pathrobotics/jobs/8627330002?gh_jid=8627330002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Embedded Software Engineer – Power Electronics, Energy Storage | Redwood Materials | San Francisco, California, United States | 2 | ❌ No | 11% | <a href="https://boards.greenhouse.io/redwoodmaterials/jobs/6003203004?gh_jid=6003203004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Power Systems Engineer (Starship Avionics) | SpaceX | Hawthorne, CA | 1 | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8627410002?gh_jid=8627410002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Power Systems Engineer (Starship Avionics) | SpaceX | Starbase, TX | 1 | ❌ No | 4% | <a href="https://boards.greenhouse.io/spacex/jobs/8627222002?gh_jid=8627222002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-08 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Applied AI Engineer, Enterprise | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/01091aed-427d-4e10-8cdb-fb500cf55bb9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-07 · 10 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Frontend Engineer (Civil Aviation) | Airspace Intelligence | Boston, US | Not specified | ✅ Yes | 11% | <a href="https://jobs.ashbyhq.com/airspace-intelligence.com/7c26ea30-2680-4787-b588-b819f03d34f6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer (Data Intelligence & Analytics Team) | Cloudflare | In-Office | Not specified | ❌ No | 22% | <a href="https://boards.greenhouse.io/cloudflare/jobs/8022909?gh_jid=8022909"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Robotics Infrastructure - Autonomy & Robotics, DoorDash Air | DoorDash | San Francisco, CA | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8046909"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Planning & Controls - Autonomy & Robotics, DoorDash Air | DoorDash | San Francisco, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8046982"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, CDN Content | Vercel | Hybrid - San Francisco | 2 | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/vercel/jobs/6105394004"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| BIOS Software Engineer | Arista Networks | Nashua, NH, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/AristaNetworks/744000136210390"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Linux Kernel Software Engineer | Arista Networks | Nashua, NH, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/AristaNetworks/744000136211787"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| PCIe Software Engineer | Arista Networks | Nashua, NH, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/AristaNetworks/744000136289799"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Layer1 | Arista Networks | Nashua, NH, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/AristaNetworks/744000136210329"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Network Systems | Arista Networks | Nashua, NH, United States | Not specified | ❌ No | 4% | <a href="https://jobs.smartrecruiters.com/AristaNetworks/744000136204119"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-06 · 8 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Early Career (AI) | Notion | San Francisco, California | 2 | ❌ No | 26% | <a href="https://jobs.ashbyhq.com/notion/85947779-6b87-466a-98bc-30a640448c28"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Engineer | Jane Street | New York, New York, United States | Not specified | ❌ No | 22% | <a href="https://www.janestreet.com/join-jane-street/apply/8611307002?gh_jid=8611307002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Jane Street | New York, New York, United States | Not specified | ❌ No | 19% | <a href="https://www.janestreet.com/join-jane-street/apply/8594541002?gh_jid=8594541002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Jane Street | New York, New York, United States | Not specified | ❌ No | 19% | <a href="https://www.janestreet.com/join-jane-street/apply/8599644002?gh_jid=8599644002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Research Productivity | Anthropic | San Francisco, CA \| New York City, NY | Not specified | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5283063008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Machine Learning Researcher | Jane Street | New York, New York, United States | Not specified | ❌ No | 15% | <a href="https://www.janestreet.com/join-jane-street/apply/8384490002?gh_jid=8384490002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Growth (Early Career) | Notion | San Francisco, California | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/notion/297b4ece-765f-4eea-b1b8-46057cb6501f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Engineer in Residence, Slide AI | AI Fund | Mountain View, CA | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/AIFund/69894854-3d58-4efd-8b14-a006dbba48ca"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-04 · 31 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Robot Teleoperator (AI & Robotics) | TSMG | San Francisco, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/e7d2db1a-8084-446c-b9e8-213757c4e4fc"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | San Mateo, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/ecb520a7-f333-4a82-b5c7-d184443c7de5"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Mountain View, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/6d2b3e3e-b7fc-49d3-bc3f-58a2b8262a7d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Sunnyvale, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/fd393f82-5607-498b-a467-4a0449bad7ed"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Palo Alto, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/f0a06415-8a23-4403-a85e-19612cda0e94"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | San Jose, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/c2fe9208-578d-45c8-a9a8-965bc0cbb9e6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Milpitas, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/1d784c62-7c37-45c9-b95a-fe135d69622a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Fremont, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/783199d6-d05f-4aa7-8bd9-76c7fff49559"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Austin, TX | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/a24aa4cf-65b5-4453-8a52-bd9b1c5bb2c7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Cambridge, MA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/61db34b0-78cd-49f2-b98b-3d79aab3c57d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Watertown, MA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/9e1edc22-1a65-4069-ae32-4a17f47b0d8a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Boston, MA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/92353a99-e9ed-416a-aaaa-b32aa6f69c3e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Pittsburgh, PA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/0b9e2f88-bc99-42db-a327-a797a807653b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Seattle, WA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/3f5d68d0-cd57-4479-84ae-34d20d06afbd"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Nashville, TN | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/4fe0b9e1-6b75-40f4-80ea-c7d3ba382c10"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Columbus, OH | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/502fc237-d79b-4e50-87fe-029960a651b6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Cincinnati, OH | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/d3af3089-ed97-4114-a134-47c2b503060d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Indianapolis, IN | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/fe35332e-d011-457d-bb09-e00e3f172860"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Louisville, KY | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/c8821565-4d2c-4418-aafb-edbd68c1570b"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Atlanta, GA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/7b10e879-4680-4f46-999b-6c72082d80b8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robot Teleoperator (AI & Robotics) | TSMG | Salem, OR | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/4ef1f480-2f21-46df-8d8a-7b08056bae5a"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Milan | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/42519813-0f7f-4a8c-a274-11b5c22faac0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Madrid | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/8373c47e-4ddc-4d53-a402-ae8051a9e1ef"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Barcelona | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/be858e41-0c83-4bb4-8c58-7670a36e7832"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Bristol | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/b774cfcd-d186-430b-a573-b5f1a519af24"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Cambridge | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/7c3f5d3e-64a1-4295-a082-810bed1c4e84"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Lausanne | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/5042ec3e-341c-4818-86fc-a9bf1ea3bfac"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Zurich | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/e45bb9e7-5828-46bc-a19b-38a90ad2c2ac"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Eindhover | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/a3b84bbe-807d-413e-a1d6-0a4f889c6c5d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Toulouse | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/6df05daa-1123-46f9-8ea2-44b8c441fa42"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator | TSMG | Stuttgart | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/12dac40f-b95c-4c7f-850a-1a4b58d47a96"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-03 · 23 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Data Analyst | RAPP | Mauritius - RAPP | Not specified | ❌ No | 7% | <a href="https://job-boards.greenhouse.io/rapp/jobs/8045023"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Engineer in Residence, AI Market Intelligence & Pricing | AI Fund | Mountain View, CA | Not specified | ❌ No | 7% | <a href="https://jobs.lever.co/AIFund/a95a55a3-06ca-4e15-8c72-8d9e8255a9d6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Salem, OR | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/31652aa2-cbd6-4a9e-be8b-266a5f2e2ee1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Atlanta, GA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/9fa8b576-8b84-4248-acff-3cbccf4b1283"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Louisville, KY | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/903ebf74-87e1-49b9-a08f-50cef8673960"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Indianapolis, IN | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/dcae0a69-c313-4dab-ab45-55e7a118aea1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Cincinnati, OH | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/2472ee8d-8f8a-45ee-9470-b0f40990abe6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Columbus, OH | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/2b7f6421-de32-4cb2-93de-dbebf970b365"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Nashville, TN | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/91513134-c221-4e3e-83bb-0ea151ed36e3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Seattle, WA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/70283412-5ff2-4b4c-9b15-1cd60a516cda"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Pittsburgh, PA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/da6ba1e4-2296-4827-8c77-c94c51310b7c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Boston, MA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/75a8db90-4f3a-44cd-874f-7ec5399dc9c2"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Watertown, MA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/0b4c4a66-3426-41a3-ac24-9a01fe8110c8"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Cambridge, MA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/f400da58-8bc4-4fde-9d88-8f4add0f4684"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Austin, TX | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/5fa9927c-8cc5-4b50-831c-038d82b6326e"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Fremont, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/f5017b55-d7bc-42e9-9b54-eac8194c3b64"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Milpitas, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/1ee3707e-9ad9-4c55-9ef7-ff84fad98860"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | San Jose, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/9708783a-33ba-4f05-8357-f2767ce961a1"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Palo Alto, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/ac4d2ac4-576f-447c-b822-8d6cc24fd1d7"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Sunnyvale, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/a2975837-fb83-4eec-be99-79ed409ff158"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | Mountain View, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/c377c0b5-7c98-4e39-b36f-2f990c695069"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | San Mateo, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/0c06f414-170f-4f96-ba5d-f029cd51d9b0"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Robotics AI Data Collection Operator (Robot Trainer) | TSMG | San Francisco, CA | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/tsmg/96d404bf-6aa9-4854-8adb-fd0e6d1c5a29"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-07-02 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Intern, Deep Learning Engineer | Bot Auto | Houston, TX | Not specified | ❌ No | 22% | <a href="https://job-boards.greenhouse.io/botauto/jobs/5289440008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer Intern / Co-op | Dedalus Labs | San Francisco | Not specified | ❌ No | 11% | <a href="https://jobs.ashbyhq.com/dedalus-labs/6037de96-d9c7-418f-ad23-56bb327225a6"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-30 · 2 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer/Research Scientist, Computer Use | Anthropic | San Francisco, CA \| New York City, NY \| Seattle, WA | Not specified | ❌ No | 26% | <a href="https://job-boards.greenhouse.io/anthropic/jobs/5285246008"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer | Curri | United States | 2 | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/curri/25fff41f-da1c-4b34-9120-0d91c251a111"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-29 · 3 roles · 1 H-1B sponsor match

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Forward Deployed Software Engineer, New Grad - Commercial | Palantir | Chicago, IL | 0-2 | ✅ Yes | 22% | <a href="https://jobs.lever.co/palantir/e500bcf3-19d8-4d3c-b340-4d76e4a55b40"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| All Levels: Fullstack Software Engineer | Hadrian | Los Angeles, CA | Not specified | ❌ No | 19% | <a href="https://jobs.ashbyhq.com/hadrian-automation/68286f52-3ea7-412e-a85f-04ab21c91994"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Systems Engineer | Dedalus Labs | San Francisco | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/dedalus-labs/cc865f1c-3c3a-4e89-ab55-0021b0c34970"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-28 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer - AI Systems | Yotta Labs | United States | Not specified | ❌ No | 22% | <a href="https://jobs.ashbyhq.com/yotta/5ad886ff-a109-424e-910d-bb764a5201e9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-26 · 5 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer – Machine Learning & Robotics | Jumio | Lenexa, Kansas | 2 | ❌ No | 41% | <a href="https://job-boards.greenhouse.io/jumio/jobs/4709633005"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Agent Platform | Anduril | Washington, District of Columbia, United States | Not specified | ❌ No | 33% | <a href="https://boards.greenhouse.io/andurilindustries/jobs/5174717007?gh_jid=5174717007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer | SpaceX | Memphis, TN | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8611191002?gh_jid=8611191002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer | SpaceX | Palo Alto, CA | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8611189002?gh_jid=8611189002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Application Software Engineer | SpaceX | Starbase, TX | 2 | ❌ No | 26% | <a href="https://boards.greenhouse.io/spacex/jobs/8611118002?gh_jid=8611118002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-25 · 3 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Research Engineer/Research Scientist-Post Training | OpenAI | San Francisco | Not specified | ❌ No | 30% | <a href="https://jobs.ashbyhq.com/openai/4acc3515-887f-4bc9-8c2a-00f36ae480c3"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Infrastructure Engineer | SpaceX | Redmond, WA | 1 | ❌ No | 11% | <a href="https://boards.greenhouse.io/spacex/jobs/8604308002?gh_jid=8604308002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Research Scientist | Parallel Web Systems | San Francisco or Palo Alto | Not specified | ❌ No | 4% | <a href="https://jobs.ashbyhq.com/parallel/5fac39a3-a44d-470b-94ed-15b2239d410f"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-24 · 6 roles · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, Storage | DoorDash | San Francisco, CA; Seattle, WA; New York, NY | 2 | ❌ No | 19% | <a href="https://job-boards.greenhouse.io/doordashusa/jobs/8024644"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Applied AI Engineer, Fullstack | Ramp | New York, NY (HQ) | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/ramp/6a7e382f-240a-4952-b9e5-7fe2b3856bc9"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, ADAS | Harbinger Motors | Garden Grove, CA | Not specified | ❌ No | 15% | <a href="https://job-boards.greenhouse.io/harbingermotors/jobs/5173416007"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| Software Engineer, Dev Velocity (all levels) | Render | Remote: United States | Not specified | ❌ No | 15% | <a href="https://jobs.ashbyhq.com/render/a3f88090-5e37-43a7-b392-04b02056db6d"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer, Agentic Ad Creative (Multimodal) | NewsBreak | Mountain View, California, United States | Not specified | ❌ No | 11% | <a href="https://job-boards.greenhouse.io/newsbreak/jobs/4691989006"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
| AI Engineer, Ecosystem | Brex | Seattle, Washington, United States | Not specified | ❌ No | 7% | <a href="https://www.brex.com/careers/8606885002?gh_jid=8606885002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-23 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Founding Account Executive - Roboto AI | Unusual | Seattle, Washington | Not specified | ❌ No | 4% | <a href="https://jobs.lever.co/unusual/6db358ab-f0d5-4ff9-8585-c071e16ea37c"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-22 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer (Contract) | Civis Analytics | Chicago, IL; Washington, DC; Remote | 2 | ❌ No | 44% | <a href="https://job-boards.greenhouse.io/civisanalytics/jobs/8021887"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |

### 2026-06-21 · 1 role · 0 H-1B sponsor matches

| Role | Company | Location | YOE | H1b Sponsorship | Percentage of alignment | Apply link |
| --- | --- | --- | ---: | --- | ---: | --- |
| Software Engineer, C++ (Dragon) | SpaceX | Hawthorne, CA | 2 | ❌ No | 7% | <a href="https://boards.greenhouse.io/spacex/jobs/8601802002?gh_jid=8601802002"><img alt="Apply" src="https://img.shields.io/badge/Apply-Open-2563eb?style=flat-square"></a> |
<!-- JOBS:END -->
