# if-tutorial

Hosting some files for the initial Single Machine setup, where we will stream data from `/var/log/syslog` &rightarrow; Splunk Universal Forwarder &rightarrow; Logstash &rightarrow; InsightFinder &rightarrow; Splunk Indexer.

![Data Flow](https://raw.githubusercontent.com/insightfinder/if-tutorial/master/data_flow.jpg)

[Linked Guide](https://docs.google.com/document/d/1xG_jNUJn2PmM-kQEmG4MIYqoUfE71-1oo4pTIhLL5tg/edit?usp=sharing)

## Gitleaks setup

To help prevent secrets from being committed, developers can install Gitleaks locally and enable the repository hooks:

* Install Gitleaks. On macOS, Homebrew is a common option: `brew install gitleaks`. On Linux, users can install it using the package manager or download a release binary from the official project page at [https://github.com/gitleaks/gitleaks/releases](https://github.com/gitleaks/gitleaks/releases).
* If needed, install pre-commit. The official installation guide is available at [https://pre-commit.com/](https://pre-commit.com/). Common options include `pipx install pre-commit`, `brew install pre-commit`, or the package manager approach described there.
* Enable the hooks in this repository: `pre-commit install`
* To keep the hook definitions current, you can also run `pre-commit autoupdate` periodically.

This will run the Gitleaks checks automatically before each commit.
