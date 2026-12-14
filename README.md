# linkedin-job-search

A curated collection of LinkedIn job and recruiter-post searches for senior engineering, architecture, AI, cloud, data, platform, and GCC leadership roles.

The repository is designed for professionals who want a faster way to discover opportunities without repeatedly typing and combining complex search terms. It also makes useful searches easy to share, review, and extend as hiring trends change.

## Features

- **Two search modes:** search LinkedIn's job listings or recruiter and hiring posts.
- **Leadership-focused groups:** executive, management, principal, architecture, AI, cloud, data, strategy, and GCC roles.
- **URL-ready searches:** each query includes a direct link that opens in LinkedIn.
- **No installation required:** open the README and choose a category.
- **Open source:** copy, improve, and contribute new searches under the MIT License.

## How to use

1. Choose a search group that matches the role or specialization you want.
2. Select **Search Jobs** to search LinkedIn's jobs section.
3. Select **Search Posts** to find recruiter posts and posts containing hiring announcements.
4. Sign in to LinkedIn if prompted.
5. Refine the results with LinkedIn's filters, such as location, company, date posted, experience level, and work arrangement.

Search results vary by LinkedIn account, region, sign-in status, and whether LinkedIn is currently indexing a matching post or job. The list is a starting point rather than a guaranteed inventory of all available roles.

## Search groups

| Group | Example roles or topics |
| --- | --- |
| Executive Engineering Leadership | CTO, Head of Engineering, Engineering Director, VP Engineering |
| Senior Engineering Management | Engineering Manager, Senior Director, Engineering Lead |
| Principal, Staff & Distinguished Engineering | Principal Engineer, Staff Engineer, Distinguished Engineer |
| Enterprise, Solution & Cloud Architecture | Enterprise Architect, Solution Architect, Cloud Architect |
| AI, GenAI & LLM Architecture | Head of AI, AI Architect, GenAI, LLM |
| Platform, Cloud & Reliability Leadership | Platform Engineering, Cloud Engineering, SRE, DevSecOps |
| Technology Strategy & Transformation | Digital Transformation, Technology Modernization |
| Data, Platform & Distributed Systems | Data Engineering, Data Architecture, Distributed Systems |
| GCC & India Leadership | GCC, IDC, engineering director, technology head, VP |

## Customizing a search

Each query combines role names with Boolean-style operators:

- `OR` broadens a search by including any of the listed terms.
- `AND` narrows a search by requiring another concept or expression.
- Quoted phrases, such as `"Engineering Director"`, keep multiple words together.
- Parentheses group related terms into an expression.

For example, this query searches for GCC or IDC organizations with a selected set of leadership titles:

```text
(GCC OR IDC) AND ("Engineering Director" OR "Technology Head" OR "VP")
```

To create a narrower search:

1. Add a location in LinkedIn's location filter or by refining the URL.
2. Add a company or industry.
3. Set date-posted or experience-level filters.
4. Combine the role terms with specific technologies, such as `"GenAI"` or `"Distributed Systems"`.
5. Save promising searches or set LinkedIn job alerts where available.

LinkedIn may interpret Boolean operators differently in each search interface. If a post search returns unexpected results, try copying the plain-text query into LinkedIn's search box and adjusting quotes or parentheses.

## Tips

- Use **Search Posts** for direct hiring announcements that may not yet appear as formal job listings.
- Check recruiter profiles and company pages after identifying a promising post.
- Search a category again over time because new jobs and posts are added frequently.
- Verify role level, location, compensation, employment type, and remote eligibility directly with the employer.
- Do not provide personal or financial information to unverified recruiters.

## Project structure

- `README.md` - search categories, usage documentation, and direct LinkedIn links.
- `LICENSE` - MIT License terms.
- `CONTRIBUTING.md` - guidance for proposing changes.
- `CODE_OF_CONDUCT.md` - community participation expectations.
- `SECURITY.md` - security issue reporting guidance.
- `.github/ISSUE_TEMPLATE/` - templates for bug reports and content suggestions.

## Search groups

### 1. Executive Engineering Leadership

```text
("CTO" OR "Head of Engineering" OR "Engineering Director" OR "VP Engineering" OR "Technology Director")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22CTO%22%20OR%20%22Head%20of%20Engineering%22%20OR%20%22Engineering%20Director%22%20OR%20%22VP%20Engineering%22%20OR%20%22Technology%20Director%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22CTO%22%20OR%20%22Head%20of%20Engineering%22%20OR%20%22Engineering%20Director%22%20OR%20%22VP%20Engineering%22%20OR%20%22Technology%20Director%22%29)

### 2. Senior Engineering Management

```text
("Engineering Manager" OR "Senior Engineering Manager" OR "Senior Director" OR "Engineering Lead")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22Engineering%20Manager%22%20OR%20%22Senior%20Engineering%20Manager%22%20OR%20%22Senior%20Director%22%20OR%20%22Engineering%20Lead%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22Engineering%20Manager%22%20OR%20%22Senior%20Engineering%20Manager%22%20OR%20%22Senior%20Director%22%20OR%20%22Engineering%20Lead%22%29)

### 3. Principal, Staff & Distinguished Engineering

```text
("Principal Engineer" OR "Senior Principal Engineer" OR "Staff Engineer" OR "Distinguished Engineer" OR "Engineering Fellow")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22Principal%20Engineer%22%20OR%20%22Senior%20Principal%20Engineer%22%20OR%20%22Staff%20Engineer%22%20OR%20%22Distinguished%20Engineer%22%20OR%20%22Engineering%20Fellow%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22Principal%20Engineer%22%20OR%20%22Senior%20Principal%20Engineer%22%20OR%20%22Staff%20Engineer%22%20OR%20%22Distinguished%20Engineer%22%20OR%20%22Engineering%20Fellow%22%29)

### 4. Enterprise, Solution & Cloud Architecture

```text
("Enterprise Architect" OR "Solution Architect" OR "Principal Architect" OR "Cloud Architect" OR "Chief Architect")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22Enterprise%20Architect%22%20OR%20%22Solution%20Architect%22%20OR%20%22Principal%20Architect%22%20OR%20%22Cloud%20Architect%22%20OR%20%22Chief%20Architect%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22Enterprise%20Architect%22%20OR%20%22Solution%20Architect%22%20OR%20%22Principal%20Architect%22%20OR%20%22Cloud%20Architect%22%20OR%20%22Chief%20Architect%22%29)

### 5. AI, GenAI & LLM Architecture

```text
("Head of AI" OR "Director of AI" OR "AI Architect" OR "GenAI" OR "LLM")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22Head%20of%20AI%22%20OR%20%22Director%20of%20AI%22%20OR%20%22AI%20Architect%22%20OR%20%22GenAI%22%20OR%20%22LLM%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22Head%20of%20AI%22%20OR%20%22Director%20of%20AI%22%20OR%20%22AI%20Architect%22%20OR%20%22GenAI%22%20OR%20%22LLM%22%29)

### 6. Platform, Cloud & Reliability Leadership

```text
("Platform Engineering" OR "Cloud Engineering" OR "Infrastructure Engineering" OR "SRE" OR "DevSecOps")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22Platform%20Engineering%22%20OR%20%22Cloud%20Engineering%22%20OR%20%22Infrastructure%20Engineering%22%20OR%20%22SRE%22%20OR%20%22DevSecOps%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22Platform%20Engineering%22%20OR%20%22Cloud%20Engineering%22%20OR%20%22Infrastructure%20Engineering%22%20OR%20%22SRE%22%20OR%20%22DevSecOps%22%29)

### 7. Technology Strategy & Transformation

```text
("Technology Strategy" OR "Digital Transformation" OR "Technology Modernization" OR "Engineering Transformation")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22Technology%20Strategy%22%20OR%20%22Digital%20Transformation%22%20OR%20%22Technology%20Modernization%22%20OR%20%22Engineering%20Transformation%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22Technology%20Strategy%22%20OR%20%22Digital%20Transformation%22%20OR%20%22Technology%20Modernization%22%20OR%20%22Engineering%20Transformation%22%29)

### 8. Data, Platform & Distributed Systems

```text
("Head of Data" OR "Director of Data Engineering" OR "Data Architect" OR "Data Platform" OR "Distributed Systems")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28%22Head%20of%20Data%22%20OR%20%22Director%20of%20Data%20Engineering%22%20OR%20%22Data%20Architect%22%20OR%20%22Data%20Platform%22%20OR%20%22Distributed%20Systems%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28%22Head%20of%20Data%22%20OR%20%22Director%20of%20Data%20Engineering%22%20OR%20%22Data%20Architect%22%20OR%20%22Data%20Platform%22%20OR%20%22Distributed%20Systems%22%29)

### 9. GCC & India Leadership

```text
(GCC OR IDC) AND ("Engineering Director" OR "Technology Head" OR "VP")
```

[Search Jobs](https://www.linkedin.com/jobs/search/?keywords=%28GCC%20OR%20IDC%29%20AND%20%28%22Engineering%20Director%22%20OR%20%22Technology%20Head%22%20OR%20%22VP%22%29) | [Search Posts](https://www.linkedin.com/search/results/content/?keywords=Hiring%20AND%20%28GCC%20OR%20IDC%29%20AND%20%28%22Engineering%20Director%22%20OR%20%22Technology%20Head%22%20OR%20%22VP%22%29)

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for suggested ways to contribute and submit changes.

## Security

See [SECURITY.md](SECURITY.md) for instructions on reporting vulnerabilities.

## License

This project is licensed under the [MIT License](LICENSE).
