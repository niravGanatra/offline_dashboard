# KPI definitions and formulas

Generated from `src/js/08-kpi.js` – the same plain-English explanations, ELI5 examples, and formulas are shown in the dashboard ⓘ tooltips.

## OPD visits

- **In plain English:** How many outpatient doctor consultations were billed (clinic visits where the patient goes home the same day).
- **Simple example (ELI5):** If Priya visits a heart doctor in the morning and a skin doctor in the afternoon, that counts as 2 OPD visits. If one bill is cancelled and refunded (-1), the two cancel out to 0.
- **Definition:** Number of billed outpatient consultations (a visit = one consultation line on the OPD Foot Fall report).
- **Calculation:** Add up the Qty column across all rows of the OPD Foot Fall report in the selected dates. Cancelled/reversed bills (Qty = -1) automatically cancel out the original (+1).
- **Authoritative source:** OPD Foot Fall (opd_footfalls.xls). Reconciles exactly with the hospital Doctor-wise report (New + Repeat + Follow-up).
- **Limitations:** Video consults are counted separately. One person seeing two doctors on the same day counts as 2 visits.

## Unique OPD patients

- **In plain English:** How many different people came to the outpatient clinic—counting each person only once, no matter how many times they visited.
- **Simple example (ELI5):** If Rahul visits the clinic 3 times this week, OPD visits = 3, but Unique OPD patients = 1. Just like counting distinct guests at a café rather than cups of coffee sold.
- **Definition:** Distinct patients (by hospital number) with at least one net-positive OPD visit in the period.
- **Calculation:** Count unique privacy-masked hospital numbers whose total net Qty is greater than 0 during the selected period.
- **Authoritative source:** OPD Foot Fall.
- **Limitations:** Cannot be added across days or months—if Rahul visits Monday and Tuesday, the 2-day total is 1 unique patient, not 1 + 1 = 2.

## Video consults

- **In plain English:** How many online video or tele-consultations were billed.
- **Simple example (ELI5):** Think of these as clinic visits done over a video call from home instead of walking into the hospital.
- **Definition:** Billed video/tele consultations.
- **Calculation:** Add up the Qty column on the Video Consult footfall report (vc.xls).
- **Authoritative source:** VC footfall report.
- **Limitations:** The hospital Doctor-wise summary sometimes counts VC differently (e.g. 72 vs 87 on the sample day); the VC footfall file is used as the authoritative source.

## New / Repeat / Follow-up

- **In plain English:** Splits outpatient visits by whether the hospital billed the visit as New, Repeat, or a Follow-up.
- **Simple example (ELI5):** A "New" visit is like opening a fresh case with a doctor; a "Follow-up" is coming back within the doctor’s free/discounted review window; a "Repeat" is returning later for another regular consultation.
- **Definition:** Hospital-defined visit type of each consultation.
- **Calculation:** Add up Qty grouped by the "New/Repeat/Follow Up" column on the OPD Foot Fall report.
- **Authoritative source:** OPD Foot Fall.
- **Limitations:** Assigned by hospital billing rules—"New" here can mean new to that doctor/department, not necessarily first time ever at the hospital (see Newly registered patients for first-ever visitors).

## Appointments

- **In plain English:** How many clinic slots were booked (and not cancelled) in the appointment system.
- **Simple example (ELI5):** If 100 people book slots and 10 call to cancel beforehand, Appointments = 90.
- **Definition:** Appointment-system entries that were not cancelled.
- **Calculation:** Count rows on the OP Summary report where Cancelled is NOT "YES", grouped by Appointment Date.
- **Authoritative source:** OP Summary (opsummary.xls).
- **Limitations:** Includes walk-in patients who were entered into the appointment system at the front desk.

## Appointments cancelled

- **In plain English:** How many booked clinic appointments were called off before the visit.
- **Simple example (ELI5):** Out of 100 bookings, if 12 patients ring up to cancel their slot, Cancelled appointments = 12.
- **Definition:** Appointment-system entries marked Cancelled = YES.
- **Calculation:** Count of rows on the OP Summary report where Cancelled = YES.
- **Authoritative source:** OP Summary (opsummary.xls).
- **Limitations:** Cancelled bookings sometimes lack an appointment date; the dashboard uses the cancellation date or the file’s main date.

## Appointment no-shows

- **In plain English:** How many patients kept their appointment (did not cancel), yet never showed up.
- **Simple example (ELI5):** Imagine a restaurant holding 50 confirmed tables and 10 guests simply never arrive—those 10 empty slots are no-shows.
- **Definition:** Non-cancelled appointment entries marked No Show = YES.
- **Calculation:** Count of rows on OP Summary where Cancelled ≠ YES and No Show = YES.
- **Authoritative source:** OP Summary (opsummary.xls).
- **Limitations:** Depends on front-desk staff accurately marking patients who did not arrive.

## No-show rate

- **In plain English:** The percentage of expected patients (booked and not cancelled) who simply did not turn up.
- **Simple example (ELI5):** If 100 people are expected to arrive today and 15 never show up, the No-show rate is 15%. Lower is better because empty slots waste doctor time.
- **Definition:** Share of non-cancelled appointments where the patient did not arrive.
- **Calculation:** No-shows ÷ non-cancelled appointments (shown as a percentage).
- **Authoritative source:** OP Summary.
- **Limitations:** Depends on staff marking "No Show" consistently.

## Cancellation rate

- **In plain English:** The percentage of all booked appointments that were cancelled.
- **Simple example (ELI5):** If 200 appointments were created and 20 were cancelled, the Cancellation rate is 20 ÷ 200 = 10%.
- **Definition:** Share of all appointment entries that were cancelled.
- **Calculation:** Cancelled appointments ÷ all appointment entries (cancelled + active).
- **Authoritative source:** OP Summary.
- **Limitations:** Cancelled rows without an appointment date are assigned their cancellation date or the file’s dominant date.

## Encounters registered

- **In plain English:** Every visit or service ticket opened in the hospital software—OPD, Emergency, Inpatient, Lab, Home Care, and more combined.
- **Simple example (ELI5):** Think of this like the total number of entry passes printed at the hospital gate across ALL counters—not just patients staying overnight in a bed.
- **Definition:** All encounters created in the hospital system on the day (OP, ER, IP, diagnostics, home care …).
- **Calculation:** Count of Episode Numbers on the Admission List – ALL report, by Admission Date.
- **Authoritative source:** Admission List (AdmissionList.xls).
- **Limitations:** Despite the report name "Admission List", ~72% of its rows are outpatient visits. Always use "Admissions (IPD)" for overnight/inpatient admissions.

## Newly registered patients

- **In plain English:** First-time visitors who are registering at the hospital for the very first time.
- **Simple example (ELI5):** Like a gym counting brand-new members signing up today, separate from existing members swiping in again.
- **Definition:** Encounters flagged "New" in the Newly Registered column (first-ever hospital registration).
- **Calculation:** Count of rows in Admission List – ALL where Newly Registered = New.
- **Authoritative source:** Admission List – ALL.
- **Limitations:** If a brand-new patient opens two separate encounter tickets on their first day, each ticket is counted.

## Newly registered patients

- **In plain English:** First-time visitors registering at the hospital for the very first time.
- **Simple example (ELI5):** If 300 people visit the hospital today and 40 have never been here before, Newly registered patients = 40.
- **Definition:** Encounters flagged "New" in Newly Registered (first-ever registration).
- **Calculation:** Count of rows in Admission List – ALL where Newly Registered = New.
- **Authoritative source:** Admission List – ALL.
- **Limitations:** Counted per encounter; one brand-new patient opening two tickets on day 1 counts twice.

## Admissions (IPD)

- **In plain English:** How many patients were formally admitted to a hospital bed (including short day-care beds).
- **Simple example (ELI5):** Like checking how many new guests checked into a hotel today. If 50 patients get admitted to wards or day-care beds today, Admissions = 50.
- **Definition:** Patients admitted to inpatient care (including day-care admissions).
- **Calculation:** Count of unique Episode Numbers on the Inpatient List by Admission Date (day-care is also broken out separately).
- **Authoritative source:** Inpatient List (authoritative); cross-checked against "I…" episodes in Admission List – ALL.
- **Limitations:** Only counts dates for which an Inpatient List file has been loaded.

## Day-care admissions

- **In plain English:** Patients admitted to a bed for a short procedure (like chemotherapy, dialysis, or minor surgery) who go home the same day.
- **Simple example (ELI5):** Like booking a hotel room for a few hours in the daytime without staying overnight.
- **Definition:** Admissions whose Admission Bed Category contains "DAYCARE".
- **Calculation:** Count of inpatient admissions with DAYCARE in the bed category.
- **Authoritative source:** Inpatient List.
- **Limitations:** Relies on the hospital bed category text containing the word "DAYCARE".

## Emergency vs other admissions

- **In plain English:** Shows how many admissions came in urgently through Emergency versus planned/scheduled admissions.
- **Simple example (ELI5):** Out of 100 patients admitted today, if 25 rushed in via the Emergency room (E) and 75 came for planned treatment (O), Emergency share = 25%.
- **Definition:** Admissions split by the hospital "Patient Category" flag (E / O).
- **Calculation:** Count of admissions grouped by Patient Category: E = Emergency, O = Non-emergency (planned / elective / other).
- **Authoritative source:** Inpatient List.
- **Limitations:** The meaning of code "O" as non-emergency/other is inferred from the exports; confirm with hospital IT.

## Inpatient census

- **In plain English:** How many admitted patients are actually occupying hospital beds at the end of the day.
- **Simple example (ELI5):** Think of a hotel at midnight: if 100 guests were already staying, 20 checked in today, and 15 checked out, tonight’s Census = 105. You NEVER add Monday’s census + Tuesday’s census because the same sleeping guest would be counted twice!
- **Definition:** Patients in hospital at end of day: admitted on or before the day and not yet discharged.
- **Calculation:** Reconstructed day-by-day from admission dates and discharge dates across Inpatient List, Discharge List, and Discharge Report.
- **Authoritative source:** Inpatient List, Discharge List, Discharge Report.
- **Limitations:** Shows a lower bound: patients admitted before your earliest loaded report who are still in hospital are invisible until earlier files are loaded.

## Bed occupancy

- **In plain English:** What percentage of the hospital’s beds are currently full.
- **Simple example (ELI5):** If the hospital has 200 beds and 160 patients are in-house tonight (Census = 160), Bed occupancy = 160 ÷ 200 = 80%.
- **Definition:** Inpatient census divided by operational bed capacity.
- **Calculation:** Census ÷ total beds entered in Settings.
- **Authoritative source:** Reconstructed Census + manual bed capacity (Settings).
- **Limitations:** Shows "Unavailable" until you type your hospital’s bed count in Settings; also inherits the census lower-bound caveat.

## Discharges

- **In plain English:** How many admitted patients completed their stay and left the hospital.
- **Simple example (ELI5):** Like counting how many hotel guests checked out today. If 45 inpatients were sent home today, Discharges = 45.
- **Definition:** Inpatients discharged in the selected period.
- **Calculation:** Count of unique Episode Numbers on the Discharge List by Discharge Date (falls back to the Discharge Report only on dates with no Discharge List).
- **Authoritative source:** Discharge List (authoritative); Discharge Report as fallback.
- **Limitations:** The Discharge Report only lists patients whose final bill is ready (~10% fewer on the sample day), which is why the Discharge List is preferred.

## Average length of stay (ALOS)

- **In plain English:** On average, how many days an admitted patient stays in the hospital before going home.
- **Simple example (ELI5):** If Patient A stayed 2 days and Patient B stayed 4 days, the average length of stay is (2 + 4) ÷ 2 = 3 days. Shorter ALOS (safely) frees up beds faster.
- **Definition:** Mean number of days between admission and discharge across discharged stays.
- **Calculation:** Average of hospital-reported LOS (or Discharge Date − Admission Date when hospital LOS is absent). Day-care (0 days) is also shown separately.
- **Authoritative source:** Discharge List / Inpatient List / Discharge Report.
- **Limitations:** Lists only have dates (not exact hours), whereas the Discharge Report uses hours—so date math can differ by ±1 day; hospital-reported LOS is preferred when available.

## Long-stay patients

- **In plain English:** Patients who have been in the hospital longer than the normal threshold (default: more than 7 days).
- **Simple example (ELI5):** If your threshold is 7 days and a patient has been in a ward for 11 days, they appear on this watch-list so teams can review discharge planning or complex care.
- **Definition:** Inpatients whose stay exceeds the long-stay threshold configured in Settings (default 7 days).
- **Calculation:** For patients still in hospital: (latest data date − admission date) > threshold. For discharged patients: LOS > threshold.
- **Authoritative source:** Unified Stay record (Inpatient List + Discharge List + Discharge Report).
- **Limitations:** Currently in-house long-stay patients are only visible if an Inpatient List covering their admission date was loaded.

## Net revenue

- **In plain English:** The actual billed money earned by the hospital after subtracting discounts and refunds.
- **Simple example (ELI5):** If a patient’s tests cost ₹1,000 (Gross), they get a ₹100 discount, and nothing is refunded, Net revenue = ₹900.
- **Definition:** Billed revenue after discounts and refunds, at the individual service-line level.
- **Calculation:** Add up Net Amount across all lines of the Revenue Service Wise report by Bill Date (negative refund/credit lines are netted automatically).
- **Authoritative source:** Revenue Service Wise report.
- **Limitations:** Never adds the repeated bill-level total ("Bill Amt"). Kept separate from final IP Discharge Bills so inpatient money is never double-counted.

## Gross revenue

- **In plain English:** The full sticker price of all hospital services billed, before any discounts are taken off.
- **Simple example (ELI5):** Think of the MRP tag on items in a shopping cart before applying a coupon code. If services total ₹1,000 before a ₹100 discount, Gross revenue = ₹1,000.
- **Definition:** Total billed amount before discounts.
- **Calculation:** Add up the Item Amount (Itm Amt) column on the Revenue Service Wise report.
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** Validated on every line so that Gross − Discount = Net.

## Discounts

- **In plain English:** Total rupees knocked off patient bills as concessions, packages, or corporate/staff discounts.
- **Simple example (ELI5):** If Gross bills are ₹10,000 and Net bills collected are ₹9,400, Discounts = ₹600.
- **Definition:** Total discount amount across service revenue lines.
- **Calculation:** Add up the Discount column on the Revenue Service Wise report.
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** Reflects line-level discounts recorded on the service-wise revenue export.

## Discount rate

- **In plain English:** What percentage of total billed price was given away as discounts.
- **Simple example (ELI5):** If Gross revenue is ₹1,00,000 and Discounts are ₹5,000, the Discount rate is 5%. Think of it as the average coupon percentage across the whole hospital.
- **Definition:** Discounts as a share of gross revenue.
- **Calculation:** Total Discount ÷ Total Gross revenue (shown as %).
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** Non-additive ratio—always calculated as total discount divided by total gross for each slice, never averaged blindly.

## OPD revenue

- **In plain English:** Net money earned from outpatient visits, outpatient diagnostics, and outpatient pharmacy.
- **Simple example (ELI5):** All the money from patients who visit clinics, get lab tests/scans, or buy medicines at the OP counter without being admitted to a bed.
- **Definition:** Net revenue from outpatient service lines and OP pharmacy.
- **Calculation:** Add up Net Amount where Service Type is "OPD Revenue" or "OPD Pharmacy".
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** Walk-in lab/radiology patients are grouped under OPD by the hospital software.

## IPD revenue (service-wise)

- **In plain English:** Net money from day-to-day services and pharmacy items billed to admitted patients.
- **Simple example (ELI5):** Like a hotel tallying room service and mini-bar charges each day while guests stay. Shown separately from final checkout invoices ("IP discharge billing") so we never count the same rupees twice.
- **Definition:** Net revenue lines billed to inpatients in the service-level report.
- **Calculation:** Add up Net Amount where Service Type is "IPD Revenue" or "IPD Pharmacy".
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** Final inpatient bills at discharge live in the Discharge Report and are displayed separately to prevent double counting.

## Emergency revenue

- **In plain English:** Net money earned from Emergency Room (ER) services and emergency pharmacy.
- **Simple example (ELI5):** All charges billed to patients treated in the Emergency/Casualty department.
- **Definition:** Net revenue from emergency service lines and ER pharmacy.
- **Calculation:** Add up Net Amount where Service Type is "EMR Revenue" or "EMR Pharmacy".
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** Patients later shifted from ER to an inpatient bed have subsequent charges billed under IPD.

## IP discharge billing (net)

- **In plain English:** The final checkout bill total for inpatients who were discharged.
- **Simple example (ELI5):** Like the final receipt handed to a hotel guest at checkout. It is shown separately from daily service-wise revenue so we don’t accidentally count the same stay twice.
- **Definition:** Net amount of final inpatient invoices for discharged stays.
- **Calculation:** Add up Net Amount on non-cancelled invoices in the Discharge Report.
- **Authoritative source:** Discharge Report (XLSX).
- **Limitations:** Cancelled invoices are excluded. Only includes discharged patients whose final bill has been generated.

## OPD consultation fees

- **In plain English:** Money earned strictly from doctor consultation charges on the OPD footfall report (excluding labs, scans, and pharmacy).
- **Simple example (ELI5):** If a patient pays ₹600 to see the doctor and ₹2,000 for blood tests, OPD consultation fee counts only the ₹600.
- **Definition:** Sum of consultation fee amounts on the OPD Foot Fall report.
- **Calculation:** Add up the Item Amount column on OPD Foot Fall.
- **Authoritative source:** OPD Foot Fall.
- **Limitations:** Covers consultation charges only; use Net revenue for full hospital billing.

## Billed episodes

- **In plain English:** How many separate patient visits or stays generated at least one bill.
- **Simple example (ELI5):** If one patient gets 5 blood tests and 2 X-rays during a single visit, that is 7 bill lines—but just 1 Billed episode.
- **Definition:** Count of distinct Episode Numbers appearing on revenue lines.
- **Calculation:** Count unique Episode No values on Revenue Service Wise in the selected period.
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** Non-additive across categories: one episode with charges in two departments appears once in each department but only once in the hospital total.

## Average revenue per encounter

- **In plain English:** The average total bill size per patient visit or stay.
- **Simple example (ELI5):** Like a supermarket’s "average basket size": if the hospital earns ₹1,00,000 across 50 patient episodes, the average revenue per encounter is ₹2,000.
- **Definition:** Net revenue divided by the number of distinct billed episodes.
- **Calculation:** Total Net Amount ÷ count of unique Episode Numbers on revenue lines.
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** One person can have multiple episodes. Always recalculated per group (never averaged across departments).

## Consultation fee per OPD visit

- **In plain English:** The average doctor consultation fee earned per outpatient visit.
- **Simple example (ELI5):** If 100 OPD visits bring in ₹60,000 in consultation fees, the fee per visit is ₹600. Drops if more free follow-ups occur.
- **Definition:** Total OPD consultation fees divided by total OPD visits.
- **Calculation:** Σ consultation fee ÷ Σ OPD visits (both from OPD Foot Fall).
- **Authoritative source:** OPD Foot Fall.
- **Limitations:** Free follow-ups pull the average down; compare alongside New/Repeat/Follow-up mix.

## OPD → IPD conversion

- **In plain English:** Out of all people who visited the outpatient clinic, what percentage actually got admitted to a bed within 30 days.
- **Simple example (ELI5):** If 100 unique patients visit OPD this week and 8 of those EXACT SAME people are admitted within the next 30 days, Conversion = 8%.
- **Definition:** Share of distinct OPD patients in the period who have an inpatient admission 0–30 days after their first visit.
- **Calculation:** Distinct linked patients (same privacy-masked hospital ID in OPD Foot Fall and Inpatient List within 0–30 days) ÷ distinct OPD patients.
- **Authoritative source:** OPD Foot Fall + Inpatient List linked by pseudonymised hospital number.
- **Limitations:** Needs 30 days of subsequent admission files to be complete; otherwise recent dates show a lower bound (labelled with a warning).

## Admissions per 100 OPD visits

- **In plain English:** A simple rough comparison of total admissions against total OPD visits—NOT tracking individual patients.
- **Simple example (ELI5):** If a department had 200 OPD visits and 10 admissions this week, the ratio is 5 per 100 OPD—even if some of those 10 admitted patients came from Emergency and never visited OPD.
- **Definition:** Simple descriptive volume ratio (NOT a true patient-level conversion rate).
- **Calculation:** 100 × Admissions ÷ OPD visits under the same filters.
- **Authoritative source:** Inpatient List ÷ OPD Foot Fall.
- **Limitations:** Patients are not linked here; departments like Dermatology or Lab naturally have very low ratios.

## Admissions per 100 OPD visits

- **In plain English:** A rough volume ratio comparing how many admissions occurred for every 100 outpatient visits (without linking individual patients).
- **Simple example (ELI5):** If Orthopaedics sees 100 OPD visits and admits 12 patients in the same period, this ratio is 12.0. Useful for rough scale comparison, not true patient conversion.
- **Definition:** Descriptive volume ratio of two independent totals—not a conversion rate.
- **Calculation:** 100 × Admissions ÷ OPD visits.
- **Authoritative source:** Inpatient List ÷ OPD Foot Fall.
- **Limitations:** Does not check whether the admitted patients came from OPD; use Patient-level OPD → IPD conversion for true linkage.

## Surgical admissions

- **In plain English:** How many admitted patients underwent a surgery or surgical procedure.
- **Simple example (ELI5):** Out of 100 patients admitted to beds, if 30 came in for an operation (like knee replacement or appendectomy), Surgical admissions = 30.
- **Definition:** Admissions flagged "Surgical" in the Surgical / Medical column of the Inpatient List.
- **Calculation:** Count of admissions where Surgical / Medical = Surgical.
- **Authoritative source:** Inpatient List.
- **Limitations:** Includes day-care surgical procedures; multiple procedures during one stay count as 1 surgical admission.

## Robotic-assisted surgeries

- **In plain English:** Surgical admissions whose surgery name mentions a robotic system (like Da Vinci, Mako, or "robot").
- **Simple example (ELI5):** The dashboard scans the Surgery Name text for keywords like "robot" or "Mako"—if 2 out of 40 surgeries mention those words, Robotic surgeries = 2.
- **Definition:** Surgical admissions whose Surgery Name matches a configurable robotic keyword (Settings).
- **Calculation:** Keyword match on Surgery Name (default keywords: robot, da vinci, davinci, mako, rosa, cuvis, versius).
- **Authoritative source:** Inpatient List.
- **Limitations:** Indicative only: the hospital reports do not contain a dedicated Robot ID or Console Surgeon column, so robot-wise/surgeon-wise breakdowns are unavailable.

## Robotic share of surgeries

- **In plain English:** What percentage of all surgical admissions used robotic assistance (based on surgery name keywords).
- **Simple example (ELI5):** If 5 out of 50 surgeries mention a robotic keyword, Robotic share = 10%.
- **Definition:** Keyword-flagged robotic admissions divided by total surgical admissions.
- **Calculation:** Robotic-assisted surgeries ÷ Surgical admissions (shown as %).
- **Authoritative source:** Inpatient List (Surgery Name).
- **Limitations:** Depends on staff writing robotic keywords in Surgery Name and your keyword list in Settings.

## Data-quality index

- **In plain English:** A 0-to-100 report card showing how clean, complete, fresh, and consistent your loaded hospital files are.
- **Simple example (ELI5):** Think of a school report card averaged across 7 subjects (Completeness, Duplicates, Valid Dates/Numbers, Consistency, Freshness, Links, and Control Totals). 95+ means very clean; below 80 means check what’s missing or broken.
- **Definition:** Transparent, configurable index across 7 quality dimensions (weights editable on the Data Quality page).
- **Calculation:** Per report: weighted average of computable dimension scores; Overall = row-weighted average across reports. Exact numerators and denominators are shown beside every score.
- **Authoritative source:** Cleaning audit, Gold model validation, and reconciliations.
- **Limitations:** A practical management aid, not a scientific standard. Freshness compares each report against the newest date in your loaded files (never the PC clock).

## Revenue concentration (Top-N, HHI, Gini)

- **In plain English:** Measures whether hospital revenue is safely spread across many doctors/departments or dangerously dependent on just a few.
- **Simple example (ELI5):** Don’t put all your eggs in one basket! If 3 star doctors generate 60% of revenue, losing one doctor hurts badly. HHI < 1,500 means nicely spread out; HHI > 2,500 means heavily concentrated. Gini runs from 0 (everyone equal) to 1 (one person earns everything).
- **Definition:** Share of attributed revenue generated by the top 1/3/5/10 members, plus Herfindahl-Hirschman Index (HHI) and Gini coefficient.
- **Calculation:** Top-N share = largest N ÷ total; HHI = Σ(share²) × 10,000; Gini measures inequality across member revenues.
- **Authoritative source:** Revenue Service Wise (consultant-attributed lines).
- **Limitations:** Excludes unattributed "Referral Doctor/OTC" lines; naturally higher in small hospitals or niche specialties.

## Opportunity prioritisation index

- **In plain English:** A 0-to-100 shortlist telling managers which specialities to look into FIRST—combining growth, size, target gap, and trends.
- **Simple example (ELI5):** Like a triage list for hospital strategy: if Cardiology is big, growing fast, and slightly behind target, it scores near 80–90 so you review it first. You can slide the weights to decide what matters most to you.
- **Definition:** Weighted average of 0–100 percentile ranks across 7 factors: growth, revenue share, target shortfall, OPD volume, admission-ratio gap, trend, and data reliability.
- **Calculation:** Each speciality is ranked 0–100 on available factors, multiplied by editable weights, and averaged (missing factors are skipped and remaining weights re-normalised).
- **Authoritative source:** Revenue, OPD Foot Fall, Inpatient List, Targets.
- **Limitations:** NOT a revenue prediction or guaranteed opportunity—just a transparent checklist of where to focus attention first.

## Anomaly detection (weekday-adjusted)

- **In plain English:** Flags days that were genuinely surprising compared to normal for THAT specific day of the week—ignoring routine Sunday dips.
- **Simple example (ELI5):** Sundays are always quieter than Mondays, so a quiet Sunday is NOT an alarm. Instead, we compare this Tuesday against the last 8 Tuesdays. If Tuesdays usually see ~1,800 visits and today had 1,100, a red "!" pops up. If the file itself has half the usual rows, an amber "DQ" warns it may just be an incomplete download!
- **Definition:** A day that is both statistically unusual versus prior same weekdays (modified z-score ≥ 3.5) AND at least 10% different.
- **Calculation:** Modified z-score = 0.6745 × (today − median) ÷ MAD over up to 8 previous same weekdays (excluding holidays & partial files). Requires ≥ 28 days of history.
- **Authoritative source:** Daily series of the metric.
- **Limitations:** Needs ≥ 28 days of data to activate. Add local public holidays in Settings so festival days aren’t flagged as surprise business drops.

## Month-end forecast (backtested)

- **In plain English:** Predicts where the full month will finish by taking actual results so far and letting 7 forecasting methods compete on your past data to pick the most accurate one.
- **Simple example (ELI5):** Imagine 7 weather forecasters predicting the last few weeks of hospital traffic. We check who had the smallest error on your real history, then ask the winner to predict the remaining days of this month!
- **Definition:** Month-to-date actual plus predicted remaining days from the method with the lowest rolling-origin backtest WAPE.
- **Calculation:** Tests 7 explainable methods (run-rate, 7-day average, weekday profile, exponential smoothing, damped Holt trend, trend × weekday, seasonal naïve) on past 7-day windows; lowest WAPE wins.
- **Authoritative source:** Daily series of the metric.
- **Limitations:** Needs ≥ 28 days for backtesting and ≥ 8 backtest windows to show a confidence band. Cannot foresee unscheduled doctor leave, camps, or outages.

## Growth %

- **In plain English:** How much a number went up or down compared to an earlier period, shown as a percentage.
- **Simple example (ELI5):** If OPD visits went from 100 last week to 120 this week, Growth = +20%. If they fell from 100 to 80, Growth = −20%.
- **Definition:** Relative change between the current period and the comparison period.
- **Calculation:** (Current − Comparison) ÷ |Comparison| × 100%. Displays "—" if the comparison period has no data.
- **Authoritative source:** Same as the underlying KPI.
- **Limitations:** Only fair to compare when both windows have complete days loaded (check "partial" pills if days are missing).

## Month-end projection (linear run-rate)

- **In plain English:** A simple "at this exact pace, where will the month end?" estimate.
- **Simple example (ELI5):** If you walked 30 km in the first 10 days of a 30-day month (3 km/day), a linear projection says you will finish at 3 × 30 = 90 km. Simple, but ignores busy Mondays vs quiet Sundays (see Forecast for weekday-aware predictions).
- **Definition:** Straight-line extrapolation of the month-to-date daily average across all days of the month.
- **Calculation:** (Month-to-date total ÷ days with data) × total calendar days in the month.
- **Authoritative source:** Same as the underlying KPI.
- **Limitations:** Assumes every remaining day will match the average so far. Hidden when fewer than 3 days are loaded in the month.

## Daily run rate vs. required run rate

- **In plain English:** Compares your current daily speed against the daily speed you need for the rest of the month to hit your target.
- **Simple example (ELI5):** Suppose you need 300 admissions this month. After 15 days you have 120 (current run rate = 8/day). You still need 180 over the remaining 15 days, so your required run rate is 12/day—you need to speed up!
- **Definition:** Current average achieved per data day compared with the daily pace required over remaining calendar days to meet target.
- **Calculation:** Current rate = MTD ÷ covered days. Required rate = max(0, Target − MTD) ÷ remaining calendar days.
- **Authoritative source:** KPI + Targets.
- **Limitations:** Remaining days are counted starting the day after the latest loaded data date.

## Target achievement

- **In plain English:** How far along you are toward your monthly goal, shown as a percentage.
- **Simple example (ELI5):** If your monthly target is ₹10 Cr and you have billed ₹7.5 Cr so far this month, Target achievement = 75%. On bullet charts, the dark inner bar is actual so far, the light bar is projected month-end, and the orange line is 100% target.
- **Definition:** Month-to-date actual divided by the monthly target.
- **Calculation:** MTD actual ÷ monthly target × 100%.
- **Authoritative source:** KPI + manually entered/imported Targets.
- **Limitations:** Targets are entered locally on the Targets page and stored only in this browser.

## Speciality growth matrix

- **In plain English:** A 4-box map sorting medical specialities by how BIG they are (left-to-right) and how FAST they are growing (bottom-to-top).
- **Simple example (ELI5):** Top-right = "Growth leaders" (big & booming!). Top-left = "Emerging opportunities" (small now, growing fast—nurture them!). Bottom-right = "Established services" (big & steady). Bottom-left = "Needs intervention" (small & shrinking—investigate!). Bigger bubbles mean more OPD visits.
- **Definition:** Quadrant scatter plot of revenue/volume share (X) vs. period-over-period growth (Y), sized by OPD visits.
- **Calculation:** Cut-off lines default to median share (X) and overall hospital growth (Y); both axes and minimum volume are configurable on Marketing Intelligence.
- **Authoritative source:** Revenue Service Wise + OPD Foot Fall.
- **Limitations:** Needs an equal-length previous period with data; specialities below the minimum volume threshold are left unclassified.

## Volume vs. average-value effect

- **In plain English:** Tells you WHY revenue changed: did more patients walk in (Volume), or did the average bill size go up (Average value)?
- **Simple example (ELI5):** Imagine a coffee shop’s sales rose by ₹1,000. Did they sell more cups of coffee (Volume effect), or did customers start buying pricier lattes instead of plain tea (Average-value effect)? The two bars always add up to the exact total rupee change!
- **Definition:** Exact variance decomposition splitting revenue change into billed-episode volume change and average revenue per episode (ARPE) change.
- **Calculation:** Volume effect = (Episodes₁ − Episodes₀) × ARPE₀. Average-value effect = (ARPE₁ − ARPE₀) × Episodes₁. Sum = exact Δ Revenue.
- **Authoritative source:** Revenue Service Wise.
- **Limitations:** New or disappeared departments in one of the periods are attributed entirely to volume.

## Cohort retention heatmap

- **In plain English:** Tracks whether patients who visited in a given week come back again in Week 1, Week 2, Week 3, and beyond.
- **Simple example (ELI5):** Suppose 200 people visited for the first time in Week 1 (row 1). If 40 of them return two weeks later, the "wk 2" box shows 20%. Darker teal = more returning patients. Blank boxes mean those future weeks haven’t happened yet.
- **Definition:** Percentage of each weekly first-visit patient cohort returning for at least one OPD visit in subsequent weeks.
- **Calculation:** Group patients by the week of their earliest loaded OPD visit (minimum 20 patients/cohort); compute % returning in wk 1..8.
- **Authoritative source:** OPD Foot Fall (linked by pseudonymised hospital number).
- **Limitations:** "First visit" means first visit inside your loaded files—returning long-time patients appear as new in the earliest loaded week.

## Statistical control chart (I-MR, ±3σ)

- **In plain English:** Shows the normal upper and lower guardrails for daily activity so you can separate everyday bumps from a real system shift.
- **Simple example (ELI5):** Think of bowling lane bumpers: as long as daily visits stay between the red dashed lines (UCL and LCL), it’s normal everyday wiggle. If a day jumps outside the lines—or 8 days in a row sit on one side of the middle line—something genuinely shifted!
- **Definition:** Individuals and Moving Range (I-MR) process control chart with ±3σ limits estimated from the baseline.
- **Calculation:** Centre = mean of first 70% of points (min 12); σ̂ = average day-to-day change ÷ 1.128; UCL/LCL = centre ± 3σ̂.
- **Authoritative source:** Daily series of the metric.
- **Limitations:** Strong weekday patterns (like quiet Sundays) widen the guardrails; prefer the weekday-adjusted anomaly markers for daily hospital volumes.

## Box plot (typical spread & outliers)

- **In plain English:** Shows the typical middle range, the exact midpoint (median), and any unusually extreme cases for each group at a glance.
- **Simple example (ELI5):** Picture lining up 100 patients from shortest stay to longest stay. The box holds the middle half of patients (25th to 75th percentile), the line inside the box is the exact middle patient (median), the whiskers show normal high/low reach, and red dots are unusual extreme cases!
- **Definition:** Tukey box-and-whisker distribution showing Q1, median, Q3, 1.5 × IQR whiskers, and outliers.
- **Calculation:** Requires ≥ 5 observations per group; outliers are points beyond Q1 − 1.5×IQR or Q3 + 1.5×IQR.
- **Authoritative source:** Underlying stay LOS or consultant metrics.
- **Limitations:** Groups with fewer than 5 values are omitted so boxes aren’t misleading.

## Pareto chart (80/20 rule)

- **In plain English:** Ranks everyone from biggest to smallest alongside a running-total line so you can quickly see how few people make 80% of the total.
- **Simple example (ELI5):** If you sort all doctors by revenue, the bars show each doctor’s rupees and the dark line climbs to 100%. Wherever that line crosses the orange 80% line tells you "just these few doctors bring in 80% of our revenue!"
- **Definition:** Ranked bar chart combined with a cumulative percentage curve and an 80% reference marker.
- **Calculation:** Sort members descending; cumulative share = running sum ÷ total (additive metrics only).
- **Authoritative source:** Revenue Service Wise (or selected additive metric).
- **Limitations:** Blocked for non-additive metrics like unique patients or ratios because their slices cannot validly sum to 100%.

## Contribution waterfall

- **In plain English:** Breaks down a total gain or loss step-by-step to show who pushed the hospital UP (green) and who pulled it DOWN (red).
- **Simple example (ELI5):** If hospital revenue grew by +₹5 L this week, a waterfall shows Cardiology (+₹8 L green), Orthopaedics (−₹4 L red), and Oncology (+₹1 L green) stacking together to explain the exact +₹5 L net change.
- **Definition:** Floating-bar bridge decomposing total period-over-period change by category.
- **Calculation:** For each category: Δ = Current − Previous; top movers shown individually, remainder grouped as "All other", ending in exact Net change.
- **Authoritative source:** Underlying additive metric across two periods.
- **Limitations:** Only valid for additive metrics (like revenue, visits, admissions) and requires comparison-period data.

## Flow diagram (Sankey)

- **In plain English:** Shows how patients or bookings flow from one stage on the left to another on the right—thicker ribbons mean more patients.
- **Simple example (ELI5):** Like a map of river streams: if a thick band flows from "OPD · Cardiology" on the left to "IPD · Cardiology" on the right, lots of cardiology clinic patients were admitted to cardiology beds.
- **Definition:** Weighted directed flow between linked source and destination categories.
- **Calculation:** Built strictly from linked records (same hospital number for OPD→IPD, or recorded booking source → speciality).
- **Authoritative source:** Linked OPD + Inpatient records, or OP Appointments Summary.
- **Limitations:** Shows observed flows only—never guesses unlinked patients or unrecorded referral sources.

## Additive, semi-additive & non-additive metrics

- **In plain English:** A safety rule that stops you from accidentally adding numbers that shouldn’t be added together.
- **Simple example (ELI5):** Visits are ADDITIVE (10 Monday + 10 Tuesday = 20 visits). Bed Census is SEMI-ADDITIVE (you can add Ward A + Ward B tonight, but never Monday + Tuesday!). Unique Patients & Rates are NON-ADDITIVE (averaging 10% and 50% doesn’t work if one group has 5 people and the other has 500!).
- **Definition:** Three aggregation classes enforced by the Visual Explorer and Gold model.
- **Calculation:** Additive: sum anywhere. Semi-additive: sum across departments on one day, but use last/average/max over time. Non-additive: recomputed from scratch inside each bucket.
- **Authoritative source:** Gold analytical model (13-gold.js).
- **Limitations:** Charts like Treemap, Pareto, and Waterfall are automatically blocked for non-additive metrics to protect accuracy.

## Data pipeline (Bronze → Silver → Gold → Intelligence)

- **In plain English:** The 4-step kitchen workflow that turns messy hospital exports into trustworthy numbers—without ever altering your original files.
- **Simple example (ELI5):** BRONZE = bringing raw groceries in and logging the receipt (original files untouched). SILVER = washing, peeling, and setting bad pieces aside (cleaning & audit). GOLD = combining ingredients into clean dishes without double-counting (unified tables). INTELLIGENCE = tasting & spotting trends, anomalies, and forecasts!
- **Definition:** Four-stage local processing architecture ensuring full auditability and zero silent data corruption.
- **Calculation:** Bronze: format sniff + provenance. Silver: 30+ cleaning rules + quarantine. Gold: date-partition replacement, episode merge, MDM, additivity model. Intelligence: stats, backtested forecasts, insights, DQ index.
- **Authoritative source:** Ingestion, cleaning, and analytical engine.
- **Limitations:** No raw file copies or patient PII are stored in IndexedDB—only cleaned analytic columns and counts.

## Master data & fuzzy matching

- **In plain English:** Finds doctor or department names that look almost identical (like small typos) and asks YOU to confirm before merging them.
- **Simple example (ELI5):** If one report says "SANDHYA NAYAK" and another says "SANDYA NAYAK", the dashboard spots the 1-letter typo and asks "Same person?" It NEVER merges doctors automatically—because "A SHETTY" and "S SHETTY" could be two totally different doctors!
- **Definition:** Human-in-the-loop entity standardisation using Jaro-Winkler, Levenshtein edit distance, token order, and initials matching.
- **Calculation:** Scores name pairs with bonuses for sharing a department and penalties (-20%) if both names appear inside the same file (suggesting two distinct people). Approved aliases persist locally.
- **Authoritative source:** Master Data module (12-mdm.js).
- **Limitations:** Doctor Codes in the hospital software are inconsistent user IDs, so human confirmation on names is required.

## Scenario planning (what-if simulation)

- **In plain English:** An interactive sandbox where you move sliders ("What if OPD grows +10%?") to see hypothetical outcomes—clearly separated from real data and forecasts.
- **Simple example (ELI5):** Like a home-loan EMI calculator: dragging the slider lets you test "what if we see 10% more patients or Dr. X takes leave?" without changing any real hospital numbers.
- **Definition:** Deterministic arithmetic simulation layered on top of the backtested baseline forecast for the remaining days of the month.
- **Calculation:** Simulated remaining = Baseline remaining × (days factor) × (1 + OPD growth + consultant effect) × conversion / average-value multipliers.
- **Authoritative source:** Backtested baseline forecast + user slider assumptions.
- **Limitations:** Purely hypothetical arithmetic—needs ≥ 28 days of history and remaining days in the current month.

## Rank correlation heatmap (Spearman)

- **In plain English:** Shows whether consultants who rank high on one metric (like OPD visits) also tend to rank high on another (like Revenue or Admissions).
- **Simple example (ELI5):** Scores go from +1.0 (dark green: move closely together, like height and shoe size) to 0 (no link) to −1.0 (red: when one is high, the other is low). Remember: moving together does NOT prove one causes the other!
- **Definition:** Spearman rank correlation coefficient across consultants for pairs of metrics.
- **Calculation:** Converts each metric to ranks across consultants in scope and computes Pearson correlation on the ranks (needs ≥ 12 consultants).
- **Authoritative source:** Consultant scorecard metrics.
- **Limitations:** Describes co-movement across doctors only; never proves causation.

## Forecast backtest (WAPE & MAE)

- **In plain English:** Grades each forecasting method on your own past data—lower numbers mean a more accurate forecast.
- **Simple example (ELI5):** MAE is the average daily miss in plain units (e.g. "off by ~50 visits/day"). WAPE is the total miss as a percentage (e.g. "4% off overall"). The method with the lowest WAPE gets the ★ star and is chosen automatically!
- **Definition:** Rolling-origin 7-day backtest accuracy metrics: Weighted Absolute Percentage Error (WAPE) and Mean Absolute Error (MAE).
- **Calculation:** MAE = average |predicted − actual| per day. WAPE = Σ|predicted − actual| ÷ Σ actual across all backtest windows (≥ 3 origins needed).
- **Authoritative source:** Forecasting engine (16-forecast.js).
- **Limitations:** Requires ≥ 28 days of history; past accuracy does not guarantee future accuracy if holidays or sudden disruptions occur.
