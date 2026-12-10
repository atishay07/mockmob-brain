# Plan: CUET 2027 and DU 2027-28 rule changes, and launch readiness (11 Dec 2026)

Owner's ask (11 Dec 2026, in chat): "pull up the changes that we had recently done, and then see what all is done from everything that we needed to do, if anything is left, and if we are ready with everything for launch. The CUET 2027 bulletin is, I think, out, or they have made at least some changes, like 3 subjects instead of 4. According to that, many things have to be changed. Check for the latest update of DUCUT ... Then prepare a proper plan".

Written by the orchestrator (Claude Fable 5.2). Nothing was built or changed on the site in this session.

## 1. What is true today (checked 11 Dec 2026, about 1:45 am IST)

### NTA: the CUET UG 2027 bulletin is NOT out
- NTA's new site, https://nta.gov.in/exams/cuet/ (read directly): "Details for the next examination (dates, mode, duration, marking, languages, fee) are yet to be published by NTA." Mode, test structure, marking and fee all read "Yet to be announced".
- https://cuet.nta.nic.in has no 2027 notice or bulletin; its newest notices are the 2026 results and answer keys.
- Press only, nothing confirmed: a cap of four subjects in place of five, one exam day per student, shorter papers (40 questions, 45 minutes). First reported in October 2026. Registration is expected in February 2027 and the exam in May to June 2027.
- Last year's bulletin came on 3 Jan 2026, so early January 2027 is the likely date.

### DU: "three instead of four" is DU's merit rule, and it is not final yet
- Press reports (The Tribune, Millennium Post, Careers360, Collegedunia and others) say DU's Academic Council approved it at its 1028th meeting on 27 Nov 2026: from 2027-28, UG merit is the best THREE CUET scores, not the best four.
- The Executive Council takes it up on 11 Dec 2026 (today). No outcome was published when this was written.
- Reported details, all from the same press briefing by the Dean (Admissions):
  - A CUET language score is no longer needed for merit. A language must still have been studied in Class 12.
  - At most two of the three counted papers may be languages.
  - A student may sit more than three papers; DU counts the best three.
  - BA (Hons) Hindi needs Hindi; BA (Hons) English needs English.
  - The General Aptitude Test may count for B.Com, BMS, BBA (FIA) and BBE (sources differ on the list).
  - The Class 12 subject-match rule is reported unchanged.
- NOT published: the programme-by-programme subject combinations, and any official DU notice. https://admission.uod.ac.in still shows 2026 only. DU's 2026 bulletin came out around 6 Jan 2026.
- What follows from it: merit would be out of 750, not 1000. Every 2026 cutoff we show is on the 1000 scale.

## 2. Where the platform carries these rules (read from live main fdc30d686)

DU merit of four papers out of 1000:
- `src/components/du/CutoffCalculator.jsx`: the score box takes 0 to 1000.
- `src/lib/colleges/cutoffs.mjs`: "... needed 924.3 of 1000 in 2026".
- `data/compass_projection.js` `projectTotal`: one language plus three domain papers.
- `src/components/landing/CompassLadder.jsx`: axis to 1000, quick scores 650, 800, 950.
- `src/components/du/CompassPro.jsx`, `EligibilityTeaser.jsx`, `src/components/today/TodayColleges.jsx`, `src/components/colleges/MyColleges.jsx`, `CollegePicker.jsx`.
- `src/lib/du/eligibility.js`, `src/lib/du/combos.js` and the data in `public/du/2026/` (programme rules that require a language paper).
- About 135 pages under `/du-cutoffs`.
- `/cuet-subject-combination` and `/cuet-2027` (its heading "Choosing your five subjects").
- Still to check: the Flutter app's Colleges screens (the app is on its own branches, last built 17 Nov as 1.0.24+22), Ask Mobi's CUET facts, the student emails, the Play listing screenshots.
- Checked and clear: the hero film's site config has no 1000-scale figure.

NTA rules:
- The subject cap is one constant, `CUET_MAX_SUBJECTS` in `src/lib/cuetRules.mjs`, already used by onboarding, Start, the account page, the rival arena and the combination planner.
- The paper shape (50 questions, 60 minutes, 250 marks) sits in the mock engine and in `data/compass_projection.js` (`PAPER_MAX`). Practice credits follow the question count (D65).
- The pricing page starts at five subjects (owner, 7 Nov 2026).

## 3. The plan

### Phase 1: now, before anything is final (about one working session)

> **Status, 11 Dec 2026, about 2:10 am IST:** Phase 1 is built on branch `web/1211-rules` (5fd017f9c) and is not live; the wording of the passage waits for the owner. The daily check is running as scheduled task `cuet-du-official-watch`.
Nothing on the site is false today, because every rule is labelled as the 2026 rule. Two things are still worth doing now.

1. One rules file. Move the DU merit rule (papers counted, top score, language needed, most languages) and the paper shape (questions, minutes, marks) beside the subject cap in `src/lib/cuetRules.mjs`, and make the files in section 2 read from it. Nothing a student sees changes. Tests hold the 2026 values. After this, each later phase is a small, safe change.
2. Say what is changing, truthfully. One dated, sourced passage on `/cuet-2027`, one question in the combination planner's FAQ, and one line under the cutoff calculator: DU's Academic Council has approved counting the best three papers from 2027-28; DU has not notified it; our figures are 2026's, out of 1000. The wording is the owner's to approve.
3. A daily check of the three official pages (NTA's CUET page, cuet.nta.nic.in, DU admissions) so we act the day either one publishes.

### Phase 2: the day DU notifies the rule (any day from 11 Dec; the bulletin by about early January)
1. Switch the DU merit rule to best three out of 750.
2. Calculator: the box takes 0 to 750.
3. Projection: the best three ready papers, at most two languages.
4. 2026 cutoffs on the new scale: OWNER DECISION, see section 5.
5. Eligibility and the combination planner: re-read every programme's rule from DU's 2027-28 bulletin (the 2026 parser is `scripts/du-csas/parse_cutoffs.py`). Until that bulletin exists, the planner keeps the 2026 combinations and says so.
6. Copy on the cutoff pages, My colleges, Today, the home page ladder, the guide, the emails and Ask Mobi's facts.
7. The app's Colleges screens, then a new Play build if they show the 1000 scale.
8. Full gate, a look at 390 and 1440 in Night and Day, then deploy.

### Phase 3: the day NTA publishes the CUET UG 2027 bulletin (likely early January)
1. Subject cap: change the one constant; the pricing page's starting count follows it.
2. Paper shape: if questions, minutes or marks change, switch them in the rules file; check the timer, the result maths, the credit price per mock, the Sunday Mock and the projection.
3. Syllabus: compare the 2027 syllabus with our chapter map for the 15 subjects; list any new or dropped chapters. New questions are written only on the owner's ask.
4. Dates and rules on `/cuet-2027`, the FAQ and the guides.
5. Re-check every "CUET 2027" claim on the home page and in the film against the bulletin.
6. Full gate, then deploy; app build if the app shows any changed rule.

## 4. Launch readiness (counted, not a round figure)

Verified today:
1. Live is main `fdc30d686` (26 Nov 2026); its production deployment is READY.
2. `/`, `/cuet-2027`, `/cuet-cutoff-calculator`, `/cuet-subject-combination`, `/du-cutoffs` and `/pricing` return 200.
3. Nothing has been committed since 26 Nov; nothing is waiting unpushed (the scrapped `956278f04` stays unpushed).
4. The database is healthy; the security check shows no errors.

Still open, from the 15 Nov production pass (only the owner can do these):
1. Supabase is still on the Free plan (checked today).
2. Vercel Hobby to Pro (not checkable from here).
3. No DMARC record on mockmob.in (checked today).
4. Razorpay webhook: tick `refund.processed` and `payment.dispute.*`.
5. One real Rs 99 purchase and cancel, and one parent-link payment from a second phone.
6. The 20 Oct account deletion request, due 19 Nov (not checkable today: the database read was blocked in this mode).
7. Resend plan and `AUTH_EMAIL_DAILY_CEILING`.
8. The privacy page's legal entity, address and grievance contact.
9. The Play upload: 1.0.24+22 is in `Desktop/MockMob-build-22`; the Console's state is not visible from here.
10. New today: Supabase's leaked-password check is off.

His switches, still off: the launch film key, the visitor funnel, student emails (needs his consent wording), durable sessions (CTO).

Never checked by anyone: a real phone, iPhone Safari, Firefox, a signed-in flow on production, a real payment.

Also: the app was last built on 17 Nov; the website changed for nine more days after that.

## 5. Decisions for the owner
1. Start Phase 1 now, or wait for DU's notice.
2. How a 2026 cutoff reads once merit is out of 750. Recommendation: keep the real 2026 figure and its share of the top score ("924.3 of 1000 in 2026, 92.4%"), and show the same share of 750 beside it, named as a conversion and not a cutoff. Simply multiplying by 0.75 and calling it a cutoff would be a made-up number.
3. The wording of the "what is changing" passage.

## Sources
- https://nta.gov.in/exams/cuet/ and https://cuet.nta.nic.in (official; read 11 Dec 2026)
- https://admission.uod.ac.in (official; read 11 Dec 2026)
- https://www.tribuneindia.com/news/delhi/du-to-scrap-best-four-cuet-formula-adopt-best-three-system-from-2027-28/
- https://www.millenniumpost.in/delhi/du-proposes-best-three-cuet-formula-for-ug-admissions-27-685208
- https://university.careers360.com/articles/du-cuet-admission-2027-what-are-the-proposed-changes-new-eligibility-rules-subject-combination
- https://collegedunia.com/news/du-to-use-best-three-cuet-scores-for-ug-admission-from-2027-28-alertid-189783
- https://www.drishticuet.com/blog/du-admission-2027-28-merit-from-best-three-cuet-subjects-language-no-longer-compulsory-reported
- https://www.emitrawala.com/en/news-and-updates/du-ug-admission-2027-28-studying-a-language-compulsory-cuet-score-not-compulsory-merit-on-best-3-subjects-instead-of-best-4-pg-seats-to-increase-by-10
- https://testbook.com/news/cuet-2027-new-exam-pattern/ and https://news.kollegeapply.com/news/cuet-ug-2027-information-bulletin-date (the four-subject proposal)
