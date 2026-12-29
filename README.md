# patito-k6-load-test

English · [Español](README.es.md)

Load tests for the [Patito online judge](https://github.com/OnlineJudgeBo/patito-client-web) with [k6](https://k6.io), run in Docker (nothing to install).

## browse.js

Anonymous users who open `START` and browse by following real links (problems, ranking,
status, contests). With probability `MENU` they go back to a link of the start page, like someone using the menu. It does not log in, submit solutions or download anything. It stops by itself if
errors go above 5 % or p95 goes above 8 s.

```bash
docker run --rm -i -e MAX=150 grafana/k6 run - < browse.js
```

| Variable | Default | What it is |
| --- | --- | --- |
| `BASE` | `https://jv.umsa.bo/oj` | judge URL |
| `START` | `contest.php?cid=3071` | start page, relative to `BASE` |
| `MAX` | `150` | concurrent users at the peak |
| `STEPS` | `10` | pages per visit after the start page |
| `MENU` | `0.3` | probability of going back to a start page link |

The summary shows the p95 of each page. While it runs, watch the server load with `docker stats`.
Run it against production at low-traffic times and with no active contests.
