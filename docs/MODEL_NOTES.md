# Model notes & limits

Educational only — not a critical-facility design, not a Tier certification,
and no substitute for a qualified engineer.

- PUE/WUE/CUE follow ISO/IEC 30134 definitions (energy over a period; the page shows a labelled instantaneous-power approximation); DCiE is from The Green Grid. User-entered factors throughout.
- Airflow uses the standard-air sensible-heat approximation (1.08 factor);
  no CFD, no airflow distribution, no humidity/latent load modelling.
- Battery runtime uses the simplified energy method (usable kWh ÷ load);
  it is not a manufacturer discharge curve and ignores ageing, temperature
  and rate-capacity effects.
- Generator derating is a labelled simplification with user coefficients;
  manufacturer curves differ. Fuel use is user-entered at the actual load.
- Availability assumes independent failures and independent repair
  (A = MTBF/(MTBF+MTTR)); common-cause failures are not modelled.
- ERF uses a labelled simplified definition (recovered heat ÷ facility power).
- High rack-density note is a labelled educational threshold, not a standard.
- Default data is a labelled synthetic sample; exports label each row's source.
- CSV import is strict with no silent normalization; energy is trapezoidal.
