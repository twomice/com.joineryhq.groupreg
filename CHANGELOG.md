## v1.2.6

- Bug-fix: was not applying 'non-attending registrant' role.
- Convert to PHP short array syntax


## v1.2.5

- Indicate support for civicrm 6.x


## v1.2.4

- Bug-fix: on 'additional participant' forms, names containing quotation marks were causing fatal JS error upon field population.
- Minor code cleanup: in JS, use $ instead of cj.
- Bug-fix: fatal error submitting Additional Participants form when event config doesn't offer 'by relationship' groupreg.
- Bug-fix: some auto-populated fields were not selected after form validation failure.
- Add hook: validateAdditionalParticipant
- Add hooks: alterOrgs, alterIndividuals.
- Fix js closures and whitespace.
- Make bhfe handling be kind to other extensions.
- Standardize support statement; add .joinery.info meta-file


## Earlier versions
[No changelog for earlier versions]
