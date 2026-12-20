# Analog card — workplace biometric access control

**Source.** CNIL, Délibération n° 2019-001 du 10 janvier 2019 — model regulation ("règlement
type") on biometric access control to premises, devices and applications at work (9 pp.,
French; translations here are the skill's).
https://www.cnil.fr/sites/cnil/files/atoms/files/deliberation-2019-001-10-01-2019-reglement-type-controle-dacces-biometrique.pdf
Read 2026-12-20; pinpoints are articles of the model regulation. Tag: `[regulator site]`.

**Status.** Requirements addressed to public and private employers in France, drafted in
mandatory terms; it supplements the GDPR and does not replace it (Art. 1). It covers **access
control only** — time-and-attendance is outside its permitted purposes (Art. 2).

**Risk frame.** Biometric data is Art. 9 data (Art. 1) and the processing is treated as likely
high risk (Art. 11). Risk is classed by who controls the stored template (Art. 7):
- **Type 1** — the person holds the only durable copy (badge, card). The default.
- **Type 2** — employer stores it, unusable without a secret the person holds. Only if Type 1
  is shown unsuitable.
- **Type 3** — employer holds a usable template. Only if Types 1 and 2 are unsuitable, with a
  "particularly detailed" justification (Arts. 7, 11).

**Controls required**
- **Necessity, documented:** why badges, passwords or other measures cannot reach the security
  level needed, and why this context needs it (Art. 3).
- **Purposes:** access to specifically identified restricted premises, devices and
  applications — nothing else (Art. 2). **Data:** a closed list — identity, job details,
  access rights, access logs (Art. 4).
- **Biometric type** justified and documented (Art. 5).
- **Retention:** raw captures only while the template is computed; templates for the life of
  the authorisation, deleted on departure; access logs six rolling months (Art. 8).
- **Information** in writing to each person before enrolment, alongside staff-representative
  consultation (Art. 9).
- **Security, as a minimum or by demonstrated equivalent:** encryption and key management,
  no template leaving the system, a non-biometric fallback at no cost or constraint, tests
  without real data, tamper detection, yearly review (Art. 10).
- **DPIA** before deployment whatever the storage type, reviewed at least every three years
  (Art. 11).

**Must-nots.** Biometrics needing a biological sample are prohibited (Art. 5). No retention of
raw captures; no template from which the original characteristic can be recomputed (Art. 8).

**Outcome wording.** No safe harbour: the controller must comply, keep the justifications
available to the CNIL, and assess the risks (Art. 11).

**Limits.** French instrument of January 2019; currency after 2019 was not checked. It says
nothing on attendance monitoring — for that, and for UK deployments, the ICO's Serco Leisure
enforcement (February 2024) is the authority, and it could not be read (see
`published-dpias.md`).
