# Metric catalogue

Generated from `src/js/13-gold.js`. **Additivity decides which charts and aggregations are allowed** (see ANALYTICAL_MODEL.md).

| Metric | Kind | Additivity | Fact | Source report | Unit | Definition |
| --- | --- | --- | --- | --- | --- | --- |
| OPD visits (`opd_visits`) | sum | additive | factOpdVisit | OPD Foot Fall | n | Number of billed outpatient consultations (a visit = one consultation line on the OPD Foot Fall report). |
| Video consults (`vc_visits`) | sum | additive | factVideoConsult | VC footfall | n | Billed video/tele consultations. |
| OPD consultation fees (footfall report) (`opd_consult_fee`) | sum | additive | factOpdVisit | OPD Foot Fall | inr | OPD consultation fees (footfall report) |
| Appointments booked (`appts_booked`) | sum | additive | factAppointment | OP Summary | n | Appointment-system entries that were not cancelled. |
| Appointments cancelled (`appts_cancelled`) | sum | additive | factAppointment | OP Summary | n | Appointments cancelled |
| No-shows (`appts_noshow`) | sum | additive | factAppointment | OP Summary | n | No-shows |
| Encounters registered (all classes) (`registrations`) | sum | additive | factEncounter | Admission List – ALL | n | All encounters created in the hospital system on the day (OP, ER, IP, diagnostics, home care …). |
| Newly registered patients (`new_registrations`) | sum | additive | factEncounter | Admission List – ALL | n | Newly registered patients |
| Admissions (`admissions`) | sum | additive | factAdmission | Inpatient List | n | Patients admitted to inpatient care (including day-care admissions). |
| Discharges (`discharges`) | sum | additive | factAdmission | Inpatient List | n | Inpatients discharged in the period. |
| Surgical admissions (`surgeries`) | sum | additive | factAdmission | Inpatient List | n | Admissions flagged Surgical on the Inpatient List. |
| Robotic-assisted surgeries (`robotic`) | sum | additive | factAdmission | Inpatient List | n | Surgical admissions whose Surgery Name contains a robotic keyword (Settings). |
| Net revenue (`revenue_net`) | sum | additive | factRevenue | Revenue Service Wise | inr | Billed revenue after discounts (service-level). |
| Gross revenue (`revenue_gross`) | sum | additive | factRevenue | Revenue Service Wise | inr | Billed amount before discounts. |
| Discounts (`revenue_discount`) | sum | additive | factRevenue | Revenue Service Wise | inr | Discounts |
| OPD revenue (net) (`revenue_opd`) | sum | additive | factRevenue | Revenue Service Wise | inr | Net revenue from outpatient service lines and OP pharmacy. |
| IPD revenue (net, service-wise) (`revenue_ipd`) | sum | additive | factRevenue | Revenue Service Wise | inr | Net revenue lines billed to inpatients in the service-level report. |
| Emergency revenue (net) (`revenue_emr`) | sum | additive | factRevenue | Revenue Service Wise | inr | Emergency revenue (net) |
| IP discharge billing (net) (`ip_bill_net`) | sum | additive | factAdmission | Inpatient List | inr | Net amount of final inpatient bills for patients discharged in the period. |
| Inpatient census (end of day) (`census`) | snapshot | semi-additive | snapshotCensus | Inpatient List + Discharge List (reconstructed) | n | Patients admitted and not yet discharged at the end of the day. Aggregate over time with last / average / max only. |
| Unique OPD patients (`opd_patients`) | distinct | non-additive | factOpdVisit | OPD Foot Fall | n | Distinct patients with a net-positive visit in the bucket (not additive across buckets). |
| Billed episodes (`rev_episodes`) | distinct | non-additive | factRevenue | Revenue Service Wise | n | Distinct episode numbers on revenue lines in the bucket. |
| Avg revenue per billed episode (`arpe`) | ratio | non-additive | factRevenue | Revenue Service Wise | inr | Net revenue ÷ distinct billed episodes in the bucket. |
| Consultation fee per OPD visit (`rev_per_visit`) | ratio | non-additive | factOpdVisit | OPD Foot Fall | inr | Σ consultation fee ÷ Σ visits. |
| No-show rate (`noshow_rate`) | ratio | non-additive | factAppointment | OP Summary | pct | No-shows ÷ non-cancelled appointments. |
| Cancellation rate (`cancel_rate`) | ratio | non-additive | factAppointment | OP Summary | pct | Cancelled ÷ all appointment entries. |
| Discount rate (`discount_rate`) | ratio | non-additive | factRevenue | Revenue Service Wise | pct | Discount ÷ gross revenue. |
| Robotic share of surgeries (keyword) (`robotic_share`) | ratio | non-additive | factProcedure | Inpatient List (Surgery Name) | pct | Robotic-flagged ÷ surgical admissions. |
| Admissions per 100 OPD visits (volume ratio) (`adm_per_100_opd`) | ratio | non-additive | factAdmission | Inpatient List | dec | Descriptive volume ratio of two independent facts – NOT a conversion rate. |
| Average length of stay (days) (`alos`) | mean | non-additive | factDischarge | Discharge List (+ Discharge Report) | dec | Mean LOS of discharges in the bucket. |

## Dimensions (dataset keys: opd, vc, appt = appointments, reg = encounters, rev = revenue lines, stay = inpatient stays)

| Dimension | Available in |
| --- | --- |
| Date (`date`) | all (time) |
| Department (`department`) | opd, vc, appt, reg, rev, stay |
| Speciality (`speciality`) | opd, vc, appt, reg, rev, stay |
| Service line (`serviceLine`) | opd, vc, appt, reg, rev, stay |
| Consultant (`consultant`) | opd, vc, appt, reg, rev, stay |
| Patient category (visit type) (`patientCategory`) | opd, vc |
| Admission type (`admissionType`) | stay |
| Day-care vs inpatient (`daycare`) | stay |
| Payer category (`payer`) | opd, vc, appt, reg, rev, stay |
| Revenue stream (`stream`) | rev |
| Service group (bill group) (`serviceGroup`) | rev |
| Services vs pharmacy (`nature`) | rev |
| Service item (`item`) | rev |
| Referral / marketing source (`referralSource`) | appt, stay, reg |
| Booking channel (`channel`) | appt |
| Surgery / package (`surgery`) | stay |
| Bed category (`bedCategory`) | stay |
| City (`city`) | reg, stay |
| PIN code (`pincode`) | opd, vc, reg |
| Encounter class (`encounterClass`) | reg |
| Hour of day (billing time) (`hour`) | opd |

## Aggregation rules

| Additivity | Examples | Allowed | Not allowed |
|---|---|---|---|
| additive | visits, admissions, net revenue, discount | sum over time and over any dimension; part-to-whole charts (stacked, treemap, Pareto, waterfall) | – |
| semi-additive | inpatient census, monthly target | sum across departments for one day; over time use last / average / max | summing over days (would count the same patient on every day) |
| non-additive | unique patients, revenue per episode, no-show rate, ALOS, admissions per 100 OPD | computed separately for each bucket from numerator and denominator (or distinct sets) | summing or averaging bucket values; part-to-whole charts; splitting by a dimension missing from either fact |
