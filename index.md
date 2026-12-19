---
title: "Executive Brief: Institutional Liability in the E-Health Era"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Executive Brief:  Institutional Liability in the E-Health Era",
  "author": {
    "@type": "Person",
    "name": "James Bryan Williams"
  },
  "isBasedOn": {
    "@type": "ScholarlyArticle",
    "name": "Institutional Liability in the E-Health Era",
    "sameAs": "https://doi.org/10.2139/ssrn.1911991",
    "sameAs": "https://digitalcommons.schulichlaw.dal.ca/cjlt/vol9/iss1/11/"
  }
}
</script>

> **Note:** This is a practitioner and research summary of the full paper available at the Canadian Journal of Law and Technology [CJLT](https://digitalcommons.schulichlaw.dal.ca/cjlt/vol9/iss1/11/) and [SSRN](https://doi.org/10.2139/ssrn.1911991).

# Institutional Liability in the E-Health Era

**Authors:** James Bryan Williams and Craig Kuziemsky
**Published:** *Canadian Journal of Law and Technology*, Vol. 9, Issue 1 (2011)
**CJLT page:** <https://digitalcommons.schulichlaw.dal.ca/cjlt/vol9/iss1/11/>
**SSRN posted:** August 18, 2011 (last revised November 10, 2012)
**DOI:** [https://doi.org/10.2139/ssrn.1911991](https://doi.org/10.2139/ssrn.1911991)
**SSRN page:** <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1911991>

---

## Abstract

> This paper discusses the liability of health care organizations for certain classes of medical error. We argue that the existing jurisprudence is outdated, containing numerous assumptions that have been rendered obsolete by the advent of electronic health information technologies. The use of information and communication technology in the health care domain has profound implications for health care organizations, health care professionals and patients. Among other effects seldom discussed in the literature, these technologies can alter the way in which health care professionals conduct their activities and exercise judgment. Responsibility for system-level errors arising from these technologies should not be attributed to individual health care professionals, as control over the technology effectively lies with either the health care organization, or higher level entities such as standards bodies or government agencies. As a result, we believe that the existing jurisprudence on liability must be reconsidered, as it has been outpaced by developments in technology and systems engineering. Since systems level errors will become more commonplace, we believe that hospitals and government agencies should no longer be absolved of responsibility in this context.
---

## 1. Core Thesis

**The Canadian common law of institutional liability rests on a model of care delivery that information and communication technologies (ICT) have made obsolete.** The doctrine still treats the hospital as a building where independent physicians practise, so most of the liability falls on individual clinicians. Modern care is different. Teams drawn from many disciplines work across sites, using ICT infrastructure that institutions build and maintain, that governments often pay for, and whose design standards are set by public agencies such as Canada Health Infoway.

**The paper's new contribution is that ICT does more than fail mechanically: it changes how clinicians observe, reason, communicate and exercise judgment.** Lawyers already accept that hardware and software can break. What doctrine has missed is that ICT design choices shape clinical thinking itself. Since institutions, not clinicians, choose and configure these systems, they are causally responsible for a growing class of errors.

**The paper is diagnostic, not prescriptive.** The authors deliberately offer no reform program. They aim to show that the status quo is inadequate on intellectual, practical and moral grounds, and that every existing legal tool they test (direct duties, vicarious liability, a new *Anns* duty, fiduciary law) is ill-suited to ICT-induced error.

---

## 2. Doctrinal Baseline: How Canadian Law Allocates Institutional Liability

### 2.1 Direct Duties

**Canadian courts recognize a limited set of direct duties that hospitals owe to patients, but they stop short of a general duty to provide non-negligent care.** The recognized duties are:

- **Duty to select competent staff.** A hospital must ensure that its staff and the physicians it grants privileges to are reasonably qualified, but it is not liable for those physicians' negligence (*Bateman v. Doiron*).
- **Duty to establish safe systems.** Hospitals must put in place systems needed for safe operation (*Granger v. Ottawa General Hospital*; *Wild v. Salvation Army Maternity Hospital*), including policies for reviewing test results (*Braun Estate v. Vaughan*).
- **Duty to supply adequate equipment.** Hospitals are liable for injury caused by inadequate or poorly maintained equipment (*Vuchar v. Toronto General Hospital*).
- **Duty to ensure coordination.** Where several specialties treat one patient, the hospital must make sure the treatment program works as a unified whole; it may delegate treatment but not responsibility (*Lachambre v. Nair*).

**The non-delegable duty of care was rejected in *Yepremian v. Scarborough General Hospital*, and most courts have followed that majority.** The Ontario Court of Appeal held that a hospital is not liable for a non-employee specialist's negligence absent a non-delegable duty, and that imposing one is a policy matter for the legislature. Houlden J.A.'s dissent argued that medical care is integral to a modern hospital and that the hospital cannot delegate responsibility for it; that view has not prevailed.

### 2.2 Vicarious Liability

**Vicarious liability covers nurses, residents and technicians, but generally not physicians, whom courts classify as independent contractors.** The doctrine requires an employment relationship and control over how the work is done. Courts have focused on remuneration and control with little analysis, even though hospitals now constrain physician conduct through binding policies and procedures.

---

## 3. Engineering Critique: How Health ICT Produces Error

### 3.1 The Systems-Error Premise

**Most medical error is systemic, and systemic errors tend to be the most serious.** The paper draws on the Canadian Adverse Events Study (adverse events in roughly 7.5% of admissions) and on patient-safety research attributing most errors to organizational and institutional factors. Errors that arise higher in an organization are amplified as they spread through it.

**Deploying ICT is a process of mutual transformation, not tool delivery.** Drawing on health-informatics research (notably Ash, Berg and Coiera), the authors argue that the organization and the system reshape each other, so system behaviour cannot be fully predicted from its technical or social parts.

### 3.2 Types of Health ICT

**The paper's analysis covers five families of systems.** These are patient-management software (scheduling/billing, EMRs, shared EHRs); decision support systems (alerts, diagnostic aids, therapy critiquing, prescribing advice, image triage); protocol systems (passive guideline references versus active systems that constrain clinician actions); networked medical devices; and collaboration tools and computerized physician order entry (CPOE).

### 3.3 Taxonomy of ICT-Induced Error

**The authors group ICT error into five tiers, running from component defects up to the spread of errors across a care network.**

#### (i) Artefact defects
**Latent design or manufacturing flaws in hardware and software can have system-wide effects,** such as a network failure that disconnects several care sites. Established engineering methods address many of these, so the paper sets them aside.

#### (ii) Implementation and operational failures
**Both the switch from legacy systems and day-to-day operation carry risks** that have caused serious injury, hospital-wide breakdowns and deaths.

#### (iii) Design–environment mismatch
**The most important category is a mismatch between system design and clinical work, which only shows up once the system is embedded in a working organization.** Its subtypes are:

- **Unanticipated uses.** Users push systems past what designers assumed. In the Therac-25 overdoses, some fatal accidents happened after operators became fast enough to outrun the software's untested assumptions.
- **Information entry and retrieval errors.**
  - *Juxtaposition hazards:* misleading interface layout leads clinicians to choose the wrong option.
  - *Interruption hazards:* forced structured data entry breaks the clinician's workflow and train of thought.
  - *Writing-as-thinking loss:* writing a note is itself a way of reasoning, and rigid structured entry disrupts it.
  - *Altered cognition:* automating vital-sign capture may weaken the manual "check-in" that used to keep anaesthetists attentive.
  - *Fragmentation:* splitting records by task cuts off the informal cross-reading that gives clinicians an overview of a case.
  - *Completeness overload:* templated text and full histories hide what matters and blur whether an entry was considered or auto-generated.
- **Communication and coordination errors.**
  - *Linear-workflow rigidity:* systems built for linear processes clash with non-linear clinical work and lead to unstable workarounds.
  - *Communicated vs. executed:* senders assume the system will notify the receiver; the phone call that confirmed someone would act disappears.
  - *Alert fatigue:* too many decision-support alerts lead clinicians to override or disable warnings, sometimes rationally.
  - *Loss of distributed checks:* CPOE can remove safeguards such as pharmacists catching prescribing errors.

#### (iv) Errors in standards
**Errors in terminology and interoperability standards (e.g., SNOMED-CT) can harm patients even when every local actor behaves flawlessly,** and clinicians who rely on those standards have almost no way to spot them.

#### (v) Error propagation
**Collaborative care turns individual errors into systemic ones** by giving flawed decisions or data a channel to spread across teams and settings.

---

## 4. Doctrinal Critique: Why Existing Tools Fail

### 4.1 Direct Duties Are Insufficient

**Each recognized direct duty covers at most a slice of ICT-induced error.** The competent-staff duty is the least useful, because these errors affect even the best practitioners. The equipment duty could reach poor interface design but not unforeseeable uses. The coordination duty might reach communication losses. "Safe systems" looks most promising but falls short for four reasons:

1. Case law ties it to written policies and procedures, while ICT risk lies in system architecture.
2. Unanticipated uses exist however safely a system is engineered.
3. Stretching "safety" to cover completeness, workflow and overload risks would make the concept meaningless.
4. Safety arguments often cut both ways (too many alerts versus too few).

### 4.2 Vicarious Liability Is Even Less Useful

**Vicarious liability depends on an individual's fault, but ICT errors come from interactions between people and software.** Blaming a nurse or technologist for them would be both difficult and pointless.

### 4.3 The Physician–Institution Tension

**ICT undermines the assumption that a physician's skill and judgment operate independently of the hospital.** *Wilson v. Swanson* frames the surgeon's undertaking as faithfully exercising average skill, knowledge and judgment. When institution-chosen systems cause distraction, alert fatigue or information overload, the institution shapes that judgment, and has more influence over it than any written policy could.

### 4.4 A New *Anns* Duty Faces Serious Obstacles

**The *Cooper v. Hobart* / *Anns* framework could support proximity, but foreseeability and policy concerns weigh heavily against a new duty.**

- **Proximity:** probably met, given medical negligence as a recognized category and patients' expectations of institutions as noted in *Yepremian*.
- **Foreseeability:** weak. Many errors appear only after deployment, come from how users adapt, and are rare.
- **Policy, by tort goal:**
  - *Compensation:* supported, since plaintiffs otherwise cannot prove individual fault; undercut by cost to a publicly funded system and by tort's poor record at compensating rare, unpredictable injuries.
  - *Deterrence:* undercut by unknowable residual risk, the futility of specific deterrence for one-off error combinations, and defensive reluctance to adopt new technology.
  - *Psychological redress:* weakly supported, given distrust of large impersonal institutions.
  - *Education and moral reinforcement:* poor fit, because no identifiable individual made a bad choice.
- **Standard of care:** no established engineering practice yet exists against which to judge an institution's ICT deployment.

### 4.5 Alternatives

**No-fault compensation and fiduciary law are the two alternatives considered, and only the first escapes the main objections.** No-fault schemes relieve courts, and their impersonal nature costs little where no individual is to blame. Fiduciary law may plausibly reach institutions (following Litman's arguments), but ICT error does not fit its core idea of a failure of loyalty, because institutions deploy systems precisely to improve care.

---

## 5. Comparison Table: Failure Modes vs. Candidate Fixes

**The table maps each ICT failure mode to the doctrinal tool that comes closest and the paper's verdict on it.** Because the paper proposes no reform, the last column records where each candidate falls short.

| ICT failure mode | Closest existing doctrine | Coverage | Candidate fix examined | Paper's assessment |
|---|---|---|---|---|
| Artefact defects / operational failure | Duty to supply adequate equipment (*Vuchar*) | Good | Existing equipment duty | Largely adequate; outside the paper's focus |
| Juxtaposition / interface hazards | Safe systems; equipment duty | Partial | Broad reading of "safe systems" | Plausible: obvious design flaws |
| Unanticipated uses | None | None | New *Anns* duty | Fails foreseeability by definition |
| Completeness and fragmentation overload | Safe systems (stretched) | Weak | New *Anns* duty | No normative design standard to apply |
| Linear workflow and workarounds | Safe systems (stretched) | Weak | New *Anns* duty | Stretches "safety" too far |
| Communicated vs. executed gap | Coordination duty (*Lachambre*) | Partial | Existing coordination duty | Possible fit |
| Alert fatigue / overload | Safe systems | Weak | New *Anns* duty | Safety arguments on both sides |
| Loss of distributed checks (CPOE) | Safe systems | Weak | New *Anns* duty | Hard to foresee and to set a standard |
| Standards / terminology errors | None at institutional level | None | Liability for systems-level actors | Undetectable locally; actor beyond current doctrine |
| Cognitive impairment blamed on a clinician | Physician negligence (*Wilson v. Swanson*) | Misallocated | Shared institutional fault | Possible case by case, not assured |
| Systemic error in general | Vicarious liability | None | No-fault compensation | Most promising alternative |
| Systemic error in general | Non-delegable duty (rejected in *Yepremian*) | None | Fiduciary duty | Fails "failure of loyalty" test |

---

## 6. Conclusion

**Holding individual practitioners responsible for errors caused by systems is untenable, and systems-level actors must eventually bear responsibility.** ICT can transform workflows, disrupt communication and affect clinicians' thinking more strongly than policies and procedures can. The resulting errors are hard to foresee, hard to fix and often only appear to be individual failures. Existing direct duties and vicarious liability cannot handle them; a new duty of care runs into foreseeability, policy and standard-of-care problems; and fiduciary law does not fit. The authors leave the remedy open but insist that such errors will become more frequent, and that revisiting institutional liability is overdue.

---

## BibTeX

```bibtex
@article{williams2011institutional,
  author    = {Williams, James Bryan and Kuziemsky, Craig},
  title     = {Institutional Liability in the E-Health Era},
  journal   = {Canadian Journal of Law and Technology},
  volume    = {9},
  number    = {1},
  year      = {2011},
  doi       = {10.2139/ssrn.1911991},
  url       = {https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1911991},
  keywords  = {ehealth, health law, vicarious liability, duties of institutions,
               medical malpractice, healthcare ICT}
}
```
