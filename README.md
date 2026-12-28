# gowrk2

Meshery supports user choice of load generator. See the [Integrating Meshery with Load Generators](https://docs.google.com/document/d/1jZMOih3Qn1ixrq1Ve6fkdZZ4TuKNoF_qfClDZTnLNcw/edit) design document for more details.

## Documentation

gowrk2 is a Go wrapper around the [wrk2](https://github.com/layer5io/wrk2) HTTP load generator. It runs a wrk2 benchmark and emits the result in a fortio-compatible JSON format so Meshery can ingest and display load-test metrics alongside other load generators.

See the [Integrating Meshery with Load Generators](https://docs.google.com/document/d/1jZMOih3Qn1ixrq1Ve6fkdZZ4TuKNoF_qfClDZTnLNcw/edit) design document for the feature design.

### Prerequisites

- Go (see `go.mod`)
- A built `wrk2` binary. The `api` package expects it at `./wrk2/wrk` by default, or at the path set by the `WRK_LOCATION` environment variable.

### Build and run

```sh
# Fetch the wrk2 source. Skip this step if wrk2/ is already present:
# `make get-wrk` clones unconditionally and fails on a non-empty directory.
make get-wrk

# Build the wrk binary (./wrk2/wrk) from the fetched source.
(cd wrk2 && make)

# Run gowrk2 against Meshery.
go run main.go
```

### Configuration

`GoWRK2Config` (in `api/gowrk2.go`) controls the test:

| Field | Meaning | Default in `main.go` |
|-------|---------|----------------------|
| `Thread` | Number of wrk2 threads | `1` |
| `DurationInSeconds` | Test duration in seconds | `30` |
| `RQPS` | Requests per second | `10` |
| `URL` | Target URL (must be absolute) | `https://meshery.io/` |
| `Labels` | Result label | `""` |
| `Percentiles` | Latency percentiles to report | `50, 75, 90, 99, 99.99, 99.999` |
| `Args` | Extra wrk2 arguments | populated from the fields above |

Edit `main.go` to change these values, then run `go run main.go`.

### Example output

`main.go` serializes the Fortio `HTTPRunnerResults` produced by `TransformWRKToFortio` (latencies in seconds, numeric values), for example:

```json
{
  "RunType": "HTTP",
  "Labels": "",
  "StartTime": "2020-01-01T00:00:00Z",
  "RequestedQPS": "10.000000",
  "RequestedDuration": "30s",
  "ActualQPS": 10.93,
  "ActualDuration": 2013308000,
  "NumThreads": 1,
  "DurationHistogram": {
    "Count": 20,
    "Min": 0.013968,
    "Max": 0.240768,
    "Sum": 0,
    "Avg": 0.0983392,
    "StdDev": 0.05384026,
    "Data": [
      {"Count": 10, "Percent": 50, "Start": 0, "End": 0.083839},
      {"Count": 15, "Percent": 75, "Start": 0.083839, "End": 0.120063},
      {"Count": 18, "Percent": 90, "Start": 0.120063, "End": 0.170751},
      {"Count": 20, "Percent": 99, "Start": 0.170751, "End": 0.240895},
      {"Count": 20, "Percent": 99.9, "Start": 0.240895, "End": 0.240895},
      {"Count": 20, "Percent": 99.99, "Start": 0.240895, "End": 0.240895},
      {"Count": 20, "Percent": 99.999, "Start": 0.240895, "End": 0.240895},
      {"Count": 20, "Percent": 100, "Start": 0.240895, "End": 0.240895}
    ],
    "Percentiles": [
      {"Percentile": 50, "Value": 0.083839},
      {"Percentile": 75, "Value": 0.120063},
      {"Percentile": 90, "Value": 0.170751},
      {"Percentile": 99, "Value": 0.240895},
      {"Percentile": 99.99, "Value": 0.240895},
      {"Percentile": 99.999, "Value": 0.240895}
    ]
  },
  "URL": "https://meshery.io/"
}
```

Meshery consumes this JSON through its fortio-compatible results path, so gowrk2 can be selected as a user's load generator of choice.
<p style="clear:both;">
<h2><a name="contributing"></a><a name="community"></a> <a href="http://slack.layer5.io">Community</a> and <a href="https://github.com/layer5io/layer5/blob/master/CONTRIBUTING.md">Contributing</a></h2>
Our projects are community-built and welcome collaboration. 👍 Be sure to see the <a href="https://layer5.io/community/newcomers">Layer5 Community Welcome Guide</a> for a tour of resources available to you and jump into our <a href="http://slack.layer5.io">Slack</a>! Contributors are expected to adhere to the <a href="https://github.com/cncf/foundation/blob/master/code-of-conduct.md">CNCF Code of Conduct</a>.

<a href="https://slack.meshery.io">

<picture align="right">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/images//slack-dark-128.png"  width="110px" align="right" style="margin-left:10px;margin-top:10px;">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/images//slack-128.png" width="110px" align="right" style="margin-left:10px;padding-top:5px;">
  <img alt="Shows an illustrated light mode meshery logo in light color mode and a dark mode meshery logo dark color mode." src=".github/readme/images//slack-128.png" width="110px" align="right" style="margin-left:10px;padding-top:13px;">
</picture>
</a>


<a href="https://meshery.io/community"><img alt="Layer5 Cloud Native Community" src=".github/readme/images/community.png" style="margin-right:8px;padding-top:5px;" width="140px" align="left" /></a>

<p>
✔️ <em><strong>Join</strong></em> any or all of the weekly meetings on <a href="https://calendar.google.com/calendar/b/1?cid=bGF5ZXI1LmlvX2VoMmFhOWRwZjFnNDBlbHZvYzc2MmpucGhzQGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20">community calendar</a>.<br />
✔️ <em><strong>Watch</strong></em> Community <a href="https://www.youtube.com/channel/UCFL1af7_wdnhHXL1InzaMvA?sub_confirmation=1">Meeting Recordings</a>.<br />
✔️ <em><strong>Access</strong></em> the <a href="https://drive.google.com/drive/u/4/folders/0ABH8aabN4WAKUk9PVA">Community Drive</a> by completing a community <a href="https://layer5.io/newcomer">Member Form</a>.<br />
✔️ <em><strong>Discuss</strong></em> in the <a href="https://discuss.layer5.io">Community Forum</a>.<br />
</p>
<p align="center">
<i>Not sure where to start?</i> Grab an open issue with the <a href="https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+org%3Alayer5io+org%3Ameshery+org%3Aservice-mesh-performance+org%3Aservice-mesh-patterns+org%3Ablowhorn-ai+label%3A%22help+wanted%22+">help-wanted label</a>.
</p>

## About Layer5

[Layer5](https://layer5.io)'s cloud native application and infrastructure management software enables organizations to expect more from their infrastructure. We embrace developer-defined infrastructure. We empower engineer to change how they write applications, support operators in rethinking how they run modern infrastructure and enable product owners to regain full control over their product portfolio.


**License**

This repository and site are available as open source under the terms of the [Apache 2.0 License](https://opensource.org/licenses/Apache-2.0).
