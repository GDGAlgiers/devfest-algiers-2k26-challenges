# Challenge 04: Transaction Forecast, an Intelligent Platform for Forecasting Payment Volumes

**Event:** DevFest Algiers 2026 · **Organized by:** GDG Algiers
**Track:** FinTech · **Authors:** SATIM Engineers

---

## Overview

Payment volumes are not constant: they vary with weekdays, pay periods, public holidays, religious festivals, sporting events and commercial campaigns, and some events cause sudden surges on a given channel, bank or period.

The goal is to help payment actors move from **reactive to anticipative** management. In three days, using **synthetic data only**, participants build a working prototype of a forecasting platform.

## Context: technical concepts

- **Time-series modeling** on aggregated data: volumes per hour or day, day of week, seasonality, public holidays and declared events.
- **Baseline vs. machine learning:** compare a simple baseline with one or more ML models, retaining the best performer on a separate test set.
- **High volume vs. technical overload:** forecasting a high volume is not the same as predicting an overload, which requires capacity thresholds or technical metrics.

## Problem statement

> How can we forecast, with measurable accuracy, the future volumes of electronic transactions and identify periods of high activity in advance, by combining historical data, an event calendar, and information declared by banks and authorized users?

## Functional requirements

A valid submission is a working prototype demonstrating the **full journey: add an event, generate a forecast, visualize it, and trigger an alert**, using synthetic or anonymized data only.

### Mandatory features

1. **Forecasting engine.** Forecasts volumes for the next hour, next 24 hours and next 7 days, from aggregated time data. Each forecast includes an uncertainty range where possible. Compares a simple baseline with at least one ML model and keeps the best on a separate test set. Detects expected peaks and unusual deviations from the usual level, and presents event effects as estimates, not certain causality.
2. **Event calendar.** A centralized calendar of payment-relevant events, distinguishing confirmed, estimated and proposed events. Each event has a title, category, start and end date/time, scope, affected channels, expected impact (low, medium, high), description, source or comment, validation status and responsible user. Can be preloaded with public holidays, religious festivals, Ramadan, school start, major sporting events and similar.
3. **User-declared events.** Authorized users can add missing events (e.g. a ticketing campaign or payment deadline). A declared event never modifies the global calendar without control: depending on profile and sensitivity it is published immediately, submitted to admin validation, or visible only to the declaring organization. A history of creations and modifications is kept.
4. **Dashboard.** Historical and forecast volumes on the same time scale, a visual calendar of events and risk periods, and filters by period, event category, channel or available scope. Shows model quality indicators: forecast error, peak detection and false-alarm rate.
5. **Configurable alerts.** Triggered when the forecast exceeds an absolute threshold or a configurable percentage increase. Each alert shows priority level, forecast horizon, reason and a suggested verification action. When no capacity thresholds or technical metrics exist, alerts say **"expected volume peak"** and never claim an infrastructure will saturate.
6. **Roles and bank access.** Distinct roles: central administrator, bank administrator, bank user; at minimum one administrator and **two simulated banks**. Each bank has named accounts and rights tied to its organization, sees only the forecasts it is authorized to view, declares its own events and tracks their validation status, with no access to other banks' data. Central administration manages accounts, event categories, validation rules, thresholds and access rights; the consolidated view is limited to authorized information.
7. **Documentation and delivery.** Concise documentation of architecture, data, modeling choices and conditions of use, with a code repository accessible to judges.

### Advanced features (optional)

- **AI assistant** (e.g. Gemini or Google AI Studio) that turns free text into a structured event submitted for validation, summarizes alerts in plain language, and answers simple questions such as "What is the next expected peak?". It never publishes an event or modifies a forecast without human validation, and relies only on platform data.
- **Synthetic technical metrics** (latency, error rate, resource usage) to illustrate the link between volume and overload risk.
- **Mobile supervision view** (Flutter or Android).
- **Wall-display view** for operations-room screens: essential indicators only, readable from a distance, refreshed periodically.

## Technical specifications

Teams are free to choose their architecture, provided they can justify it and demonstrate a working prototype. It should cover:

- **Data layer:** aggregated transaction histories, central event calendar, bank-declared events, user accounts and the audit log.
- **Forecasting engine:** combines historical volumes, calendar events and declared events to produce forecasts at +1h, +24h and +168h with an uncertainty estimate; detects expected peaks and unusual deviations; estimates event effects.
- **API and business logic:** event declaration, validation workflow, role-based access, alert rules, and history of creations and modifications.
- **Dashboard:** history and forecast on one time scale, event calendar, alerts, filters (period, event category, channel, scope) and model quality indicators.
- **Bank space:** an area separate from central administration where each bank sees only its authorized forecasts, declares its own events and tracks their validation status.
- **AI assistant (optional):** structures free-text event descriptions and explains forecasts, with human validation.

## Data and integration

### Nature of the data
- 100% synthetic and anonymized: no personal data, no cardholder identifiers (PAN), no individual transactions.
- Volumes follow an educational scenario inspired by electronic payments in Algeria; they are not official statistics of any operator.
- Timezone `Africa/Algiers`, fixed at UTC+01:00 all year, no daylight saving. Timestamps use ISO 8601 (`YYYY-MM-DDTHH:MM:SS+01:00`).

### Time coverage
- Training history: `2025-01-01T00:00:00+01:00` to `2026-10-31T23:00:00+01:00` (16,056 hours).
- Event calendar: `2025-01-01` to `2026-12-31`, including known or estimated events for late 2026.
- Teams build their own test protocol (train/test split) on the provided history.

### Provided files
`banks.csv` · `users.csv` · `transactions_hourly_train.csv` · `calendar_events.csv` · `declared_events.csv` · `event_audit_log.csv` · `peak_labels_train.csv`, with an accompanying `data_dictionary.md`. They are distributed to participants as the archive `student_pack_devFest.7z`.

## Constraints and rules

### Technical
- Timestamps follow ISO 8601 in Africa/Algiers (fixed UTC+01:00).
- A forecast must not be described as an infrastructure overload unless compared against bank capacity (`capacity_tx_per_hour`); otherwise use "expected volume peak".

### Functional
- The prototype must demonstrate the full journey: add an event, generate a forecast, visualize it, trigger an alert.
- At least one central administrator and two simulated banks, with three distinct roles.
- A bank must never access another bank's confidential data or `organisation_uniquement` events.
- A declared event must not alter the global calendar without control.
- All event creations, modifications and validations must be traceable.
- Forecasts and event effects are presented as estimates, not certainties. No critical operational decision may be automated.
- If an AI assistant is used, it receives only synthetic data, requires human validation before any action, never publishes an event or modifies a forecast on its own, and answers only from platform data.

### Operational
- Buildable within the three days of the hackathon.
- **Out of scope:** connections to real systems, integration with payment infrastructures, and production capacity forecasting.

## Evaluation criteria

| # | Criterion | What is assessed | Weight |
|---|---|---|---|
| 1 | **Forecast quality** | Error measured on test data, compared against a simple baseline | 20% |
| 2 | **Event handling** | Event calendar, adding events, and their effect on forecasts | 15% |
| 3 | **Dashboard usefulness** | Readability, filters, calendar, alerts, decision support | 15% |
| 4 | **Innovation and explainability** | Relevance of methods, interpretation of results, uncertainty | 15% |
| 5 | **Feasibility, demo and pitch** | Architecture, robustness of the demo, clarity of the pitch, potential for evolution | 15% |
| 6 | **Security and access management** | Roles, separation between banks, validation, traceability | 10% |
| 7 | **Use of AI and Google technologies** | Relevance of the AI assistant or Google services used, with clear human control | 10% |
| | **Total** | | **100%** |

## Testing and validation

Solutions are validated through the team's own evaluation on the provided history, a live demonstration and the jury's evaluation.

### Functional validation
- **Full journey** shown live: add an event, generate a forecast, visualize it, trigger an alert.
- **Model evaluation:** each team builds its own test protocol on a held-out split of the history. Compare against a simple baseline; report forecast error, peak detection and false-alarm rate; cover +1h, +24h and +168h with an uncertainty estimate.
- **Observed vs. forecast:** the dashboard allows comparing forecasts with observed volumes.
- **Data quality:** run your own quality control and exploratory analysis before training.

### Edge cases and failure scenarios
- The training data labels peaks, maintenance windows and downward incidents (`pic_événement`, `pic_inexpliqué`, `incident_baisse`, `maintenance`); use them to check model behavior on known unusual periods.
- Calendar events can be `confirmé`, `estimé` or `proposé`, and declared events `approuvé`, `rejeté` or `en_attente`; each status must be handled correctly in forecasts and the calendar.
- Channels have launch dates and no volume exists before them; forecasts must respect this.
- Never describe a forecast as an infrastructure overload without comparison to `capacity_tx_per_hour`.
- Present known model limits in the documentation.

### Security validation
- **Bank isolation:** a bank user cannot access another bank's confidential data or `organisation_uniquement` events.
- **Roles:** the three roles demonstrated, with at least one administrator and two simulated banks.
- **Event control:** a declared event does not alter the global calendar without the required validation or visibility rule.
- **Traceability:** creations, modifications and validations are recorded.
- **AI assistant (if used):** receives only synthetic data, never publishes an event or modifies a forecast without human validation, answers only from platform data.

### Reproducibility
- A code repository accessible to the judges.
- Concise documentation of architecture, data, modeling choices and conditions of use.
- The evaluation protocol (split, metrics, baseline) stated so results can be understood and checked.

### Demonstration
A final pitch with a live demo covering business value, feasibility and next steps, showing the full journey, role management and the dashboard (history, forecasts, calendar, alerts). The demo may be replayed in accelerated mode on the synthetic data, e.g. a bank declares an event, it is validated, the forecast updates, an alert fires, and observed volumes are compared with the forecast.

## Submission instructions

- **Format:** a working prototype of the platform in a **public Git repository**, with source code, the forecasting solution, the web dashboard and all required configuration files.
- **Required information:** team name and members, repository URL, deployed application URL (if available), install and run instructions, a description of the forecasting approach and technologies, and disclosure of all AI tools and models used during development.
- **Required demonstration:** forecasts for +1 hour, +24 hours and +7 days, peak detection, configurable alerts, the event calendar (including user-declared events), and role-based access with isolated data for the two simulated banks.
- **Data:** use the provided synthetic dataset or explicitly authorized anonymized data. No personal data, payment card numbers (PANs) or individual transaction records.
- **README** with setup instructions, architecture overview and everything needed to reproduce the demonstration.
- **Tag the last commit before the deadline as `final`**: the jury evaluates that commit. Any additional requirements will be communicated separately.

## Resources

- **Dataset:** `student_pack_devFest.7z`, with the synthetic files and `data_dictionary.md` (access details are given to participants by the organizers).
- **Challenge reference document:** `Transaction_Forecast_DevFest_Algiers_2026.pdf`, the original technical specification from SATIM Engineers.
