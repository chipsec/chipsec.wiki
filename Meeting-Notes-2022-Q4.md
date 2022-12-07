Attendees: intel, eclypsium

Agenda
 - Intel Innovation followup
 - ChipsecExperimental
 - PR-1604 accepted changes class functionality

Intel Innovation CHIPSEC Event
 - Brent will post info on a wiki page under "Events & Training" here: https://github.com/chipsec/chipsec/wiki

ChipsecExperimental
 - Code from Intel Innovation 2022 available in the "innovation2022" branch in https://github.com/chipsec/chipsecexperimental
 - Maintainers can put experimental prototypes there for discussion there without leaving PRs open forever

PR-1604
 - changed args to chipsec_main and chipsec_util classes so that external calls from python will break
 - we did not do a "deprecated" phase for this
 - will be released in the next minor release (1.10.0) next week
 - will add a release note informing users of potential breaking change for external callers (these should only happen in major or minor releases - not patch releases)

