# AAuth Budgets 1.0

This repository contains the AAuth Budgets 1.0 draft specification.

## Overview

This specification extends the AAuth Protocol to carry a spending ceiling from a person server to a resource. A budget is a ceiling on what an agent may consume at one resource, in a unit the resource declares. It is carried as a claim in the auth token and enforced by the resource.

## Status

This document is being worked on by the OpenID Foundation AAuth Working Group. It was contributed as [draft-hardt-aauth-budgets-00](https://datatracker.ietf.org/doc/draft-hardt-aauth-budgets/00/).

The latest published draft is at [https://openid.net/specs/aauth-budgets-1_0.html](https://openid.net/specs/aauth-budgets-1_0.html).

## Builds

You can view the latest editors' draft at [https://openid.github.io/aauth-budgets/main.html](https://openid.github.io/aauth-budgets/main.html).

Previews for each branch of this project are automatically built and published at the URL https://openid.github.io/aauth-budgets/$branchname.html.
Previews for branches associated with pending Pull Requests are accessible using this pattern.

To build locally, install [mmark](https://github.com/mmarkdown/mmark) and [xml2rfc](https://pypi.org/project/xml2rfc/), then run `make`.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) to learn how to contribute to this project.

The working group is agent native. See [AI Assistance](CONTRIBUTING.md#ai-assistance) for how AI tools and agents may be used in meetings, on the mailing list, and on GitHub.

## Contact

For further information and to get involved, please visit the [OpenID Foundation AAuth Working Group website](https://openid.net/wg/aauth/) and the [working group repository](https://github.com/openid/aauth).
