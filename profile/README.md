<div align="center">

![Helium Group](https://raw.githubusercontent.com/Helium-Group/.github/main/profile/banner.svg)

<br/>

![Location](https://img.shields.io/badge/Location-Nigeria-0F172A?style=flat-square&labelColor=111827)
![Focus](https://img.shields.io/badge/Focus-Consumer%20%26%20Dev%20Products-1D4ED8?style=flat-square&labelColor=111827)
![Workflow](https://img.shields.io/badge/Workflow-Issue--Driven%20AI%20PRs-7C3AED?style=flat-square&labelColor=111827)
![Status](https://img.shields.io/badge/Status-Active-059669?style=flat-square&labelColor=111827)

**Product studio building consumer and developer tools from Nigeria.**

</div>

<br/>

## Products

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>SportyPunter</h3>
      <p>Sports predictions and API platform. Home of the v2 prediction engine work.</p>
      <img alt="Flagship" src="https://img.shields.io/badge/Status-Flagship-7C3AED?style=flat-square"/>
      <br/><a href="https://github.com/Helium-Group/sportypunter">Helium-Group/sportypunter</a>
    </td>
    <td width="50%" valign="top">
      <h3>Redon3</h3>
      <p>Hosting and panel infrastructure for deploying and managing services.</p>
      <img alt="In development" src="https://img.shields.io/badge/Status-In%20Development-2563EB?style=flat-square"/>
      <br/><a href="https://github.com/Helium-Group/redon3">Helium-Group/redon3</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>MonaQR</h3>
      <p>QR platform for creating and managing QR experiences.</p>
      <img alt="Active" src="https://img.shields.io/badge/Status-Active-059669?style=flat-square"/>
      <br/><a href="https://monaqr.site">monaqr.site</a>
    </td>
    <td width="50%" valign="top">
      <h3>Automation &amp; Bots</h3>
      <p>Telegram and operations tooling that runs day-to-day workflows.</p>
      <img alt="Internal" src="https://img.shields.io/badge/Status-Internal-475569?style=flat-square"/>
    </td>
  </tr>
</table>

## How work flows

Any AI assistant can pick up an issue without its own GitHub account. Label the issue `ai-fix` (or comment `/ai`), and the GitHub Actions worker does the branch and pull request. Nothing reaches `main` until a person reviews and merges.

```mermaid
flowchart LR
    A["Issue + ai-fix label"] --> B["GitHub Actions AI Worker"]
    B --> C["Feature Branch & PR"]
    C --> D["Review & Merge"]
```

## Teams

| Team | Responsibility |
| --- | --- |
| [**Core Engineering**](https://github.com/orgs/Helium-Group/teams/core-engineering) | Engineering, infrastructure, and deployments |
| [**Product & Ops**](https://github.com/orgs/Helium-Group/teams/product-ops) | Product roadmap, QA, customer operations, and growth |

## Project board

All work is tracked on the [**Helium Group HQ**](https://github.com/orgs/Helium-Group/projects/1) board: Backlog, Ready, In Progress, In Review, Done.

<div align="center">
<br/>
<a href="https://heliumgroup.site">heliumgroup.site</a>
</div>
