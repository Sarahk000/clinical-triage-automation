# 🏥 Post-Discharge Symptom & Readmission Triage Prototype

A local proof-of-concept clinical triage pipeline built with **Microsoft Power Automate Desktop**, **Excel**, and **Google Gemini AI**. Designed to demonstrate how deterministic safety guardrails and LLM structured output can automate post-discharge patient symptom screening while maintaining human-in-the-loop oversight.

> **⚠️ Disclaimer:** This is a **local educational prototype using 100% synthetic patient data**. Demo thresholds (`Pain >= 8`, `Temp >= 38.5°C`) and keyword rules are not clinically validated and are not intended for real clinical deployment. Real patient data (PHI) must never be sent through public free-tier APIs.

---

## 🎯 Problem & Motivation
After hospital discharge, surgical patients often develop early warning signs of complications (infections, blood clots, respiratory distress) at home. Manually reviewing every daily patient check-in creates high administrative workload for nurses, while relying solely on generative AI introduces hallucination risks on critical emergencies.

## ⚙️ System Architecture (Defense-in-Depth)
This pipeline uses a **two-layer hybrid triage engine** with fail-safe error handling:

1. **Idempotent Queue Ingestion:** Reads `Pending` synthetic check-ins from `CheckIn_Inbox` in Excel and updates processed rows to `Processed` to prevent duplicate alerts on subsequent runs.
2. **Layer 1 — Deterministic Safety Guardrail (Rule-Based):**
   * Immediately flags rows as `Red` without waiting on an LLM if demo vital thresholds are exceeded (`Pain >= 8` or `Temp >= 38.5°C`) or if regex pattern matching detects high-risk phrases (`chest pain`, `shortness of breath`, `calf swelling`, `oozing pus`, etc.).
3. **Layer 2 — Generative AI Clinical Triage (Gemini API):**
   * Non-obvious cases are sent via REST API (`Invoke web service`) to **Gemini 3.5 Flash-Lite**, requesting a JSON response (`responseMimeType: "application/json"`).
   * Parses nested API JSON responses into standardized fields: `Risk_Tier` (`Green`, `Yellow`, `Red`), `Detected_Red_Flags`, and `Recommended_Action`.
4. **Fail-Safe Handling:**
   * JSON is parsed only when the API returns status `200`, inside an `On block error` block. If no result is produced, the record is marked `NEEDS_HUMAN_REVIEW`.
5. **Escalation & Audit Logging:**
   * Triggers an immediate on-screen escalation alert for `Red` cases and appends a timestamped audit record to `Triage_Logs`.

---

## 📸 Screenshots
### Triage Audit Logs (`Triage_Logs` Output)
![Triage Audit Logs Output](screenshots/triage_logs.png)

### Triage Audit Logs (`alert_popup` Output)
![Triage Audit Logs Output](screenshots/alert_popup.png)



---

## 📊 Evaluation & Known Limitations
* **Testing:** Tested on a small set of synthetic check-ins. A formal benchmark has not been done yet.
* **Rule limitations:** Keyword rules can miss typos or different wording, and negated phrases (e.g. "no chest pain") can cause false Red flags.
* **Routine Case Review:** `Green` records are still logged to `Triage_Logs` for nurse auditability rather than being silently discarded.
* **Prototype Limitations:** Uses local Excel files as a mock database and on-demand execution; a production hospital deployment would require an encrypted relational database, PHIPA/HIPAA-compliant infrastructure, clinical validation, and automated non-responder follow-up tracking.

---

## 🚀 How to Run Locally
1. Install **Microsoft Power Automate Desktop** (Windows 10/11).
2. Create a new blank flow and paste the contents of `flow_script.txt` into the designer (`Ctrl + V`).
3. Replace `YOUR_GEMINI_API_KEY_HERE` with a free API key from [Google AI Studio](https://aistudio.google.com).
4. Update the `Launch Excel` path to point to your local copy of `Clinical_Triage_DB_Template.xlsx`.
5. Set test rows in `CheckIn_Inbox` to `Pending` and click **Run**.
