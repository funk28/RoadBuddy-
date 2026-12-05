# RoadBuddy | Spring 2027 development schedule

**January 11 – April 30 · 16 calendar weeks · 8 Scrum sprints**

Each of the four subsystem tracks has a provisional lead. All four members share integration, testing, and demonstrations. Work starts from the fall prototypes. Sprint 5 pauses for spring break. Diamonds mark decisions, demonstrations, and other checkpoints.

```mermaid
gantt
    title RoadBuddy development and verification | Spring 2027
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    tickInterval 1week
    weekday monday
    todayMarker off

    section Semester
    MLK Day - no work                         :milestone, mlk, 2027-01-18, 0d
    Spring break - no work                    :brk, 2027-03-15, 2027-03-21
    Quiet Week                                :quiet, 2027-04-26, 2027-05-01

    section Sprints
    S1 - Verify fall prototypes               :s1, 2027-01-11, 2027-01-23
    S2 - Camera and local detection           :s2, 2027-01-25, 2027-02-06
    S3 - Store and retrieve reports           :s3, 2027-02-08, 2027-02-20
    S4 - Connect cloud verification           :s4, 2027-02-22, 2027-03-06
    S5 - Map hazards                          :s5a, 2027-03-08, 2027-03-13
    S5 resumes - Warn or reroute              :s5b, 2027-03-22, 2027-03-27
    S6 - Sync two drivers                     :s6, 2027-03-29, 2027-04-10
    S7 - Pilot and deploy                     :s7, 2027-04-12, 2027-04-24
    S8 - Validate release and present         :s8, 2027-04-26, 2027-05-01

    section Android
    Run prototype on target phone             :a1, 2027-01-11, 2027-01-16
    Connect sign-in and permissions           :a2, 2027-01-19, 2027-01-30
    Sample CameraX frames for local CV        :a3, 2027-02-01, 2027-02-06
    Attach GPS and timestamp to candidates    :a4, 2027-02-08, 2027-02-20
    Gate uploads on consent and mask images   :a5, 2027-02-22, 2027-03-06
    Add camera-off navigation                 :a6, 2027-03-08, 2027-03-13
    Pause sampling at stops and test restart  :a7, 2027-03-22, 2027-03-27
    Test battery heat and retry behavior      :a8, 2027-03-29, 2027-04-10
    Fix onboarding and package Android build  :a9, 2027-04-12, 2027-04-24

    section Backend
    Run API and coordinate regression tests   :b1, 2027-01-11, 2027-01-16
    Agree on report schema and API contract   :b2, 2027-01-19, 2027-01-23
    Deploy staging API and PostGIS schema     :b3, 2027-01-25, 2027-02-06
    Store and fetch GPS-tagged reports        :b4, 2027-02-08, 2027-02-20
    Connect VLM adapter and handle timeouts   :b5, 2027-02-22, 2027-03-06
    Index hazards along route segments        :b6, 2027-03-08, 2027-03-13
    Merge duplicates and expire stale reports :b7, 2027-03-22, 2027-03-27
    Test retries and simultaneous reports     :b8, 2027-03-29, 2027-04-10
    Load-test API and deploy release backend  :b9, 2027-04-12, 2027-04-24

    section Vision
    Select clear-weather driving footage      :v1, 2027-01-11, 2027-01-16
    Label potholes and reserve test footage   :v2, 2027-01-19, 2027-01-30
    Benchmark local model on target phone     :v3, 2027-02-01, 2027-02-13
    Label severity and calibrate thresholds   :v4, 2027-02-15, 2027-02-20
    Compare local-only and VLM predictions    :v5, 2027-02-22, 2027-03-06
    Test masking on labeled faces and plates  :v6, 2027-03-08, 2027-03-13
    Tune cloud use across road types          :v7, 2027-03-22, 2027-03-27
    Measure precision recall and latency      :v8, 2027-03-29, 2027-04-10
    Fix pilot errors and rerun held-out tests :v9, 2027-04-12, 2027-04-24

    section Navigation
    Define warning and reroute test cases     :n1, 2027-01-11, 2027-01-16
    Build replay routes with known hazards    :n2, 2027-01-19, 2027-01-30
    Connect Mapbox route and GPS replay       :n3, 2027-02-01, 2027-02-13
    Plot stored hazards on the active route   :n4, 2027-02-15, 2027-02-27
    Filter off-route hazards and show severity :n5, 2027-03-01, 2027-03-13
    Trigger warnings and request detours      :n6, 2027-03-22, 2027-03-27
    Sync two phones and test no-detour case   :n7, 2027-03-29, 2027-04-10
    Run driver trials and fix alert timing    :n8, 2027-04-12, 2027-04-24

    section Team checkpoints
    M1 - Prototype and API contract verified  :milestone, m1, 2027-01-22, 0d
    Decide weather and extra hazards          :milestone, d1, 2027-01-29, 0d
    Replay camera frames through local model  :milestone, m2, 2027-02-05, 0d
    Decide emergency vehicle scope            :milestone, d2, 2027-02-19, 0d
    M3 - Phone report retrieved from staging  :milestone, m3, 2027-02-19, 0d
    M4 - Camera to VLM to stored severity     :milestone, m4, 2027-03-05, 0d
    M5 - Warning and reroute demo             :milestone, m5, 2027-03-26, 0d
    M6 - Two-phone hazard replay passes       :milestone, m6, 2027-04-09, 0d
    Pilot with users and repeat failed cases  :qa7, 2027-04-12, 2027-04-23
    M7 - Deployed release ready for demo      :milestone, m7, 2027-04-23, 0d
    Verify deployed build on two phones       :qa8a, 2027-04-26, 2027-04-28
    Rehearse demo and finalize test evidence  :qa8b, 2027-04-28, 2027-04-30
    Present deployed system - target date     :milestone, m8, 2027-04-30, 0d
```

### Checkpoint acceptance criteria

| Target | Evidence for the sprint review |
|---|---|
| Jan 22 | Run the Android and backend prototypes. Verify that the documented report schema accepts a valid GPS-tagged report and rejects invalid coordinates. |
| Feb 5 | Replay moving-vehicle footage through CameraX and the local model on the target phone. Document the Jan 29 scope decisions for weather and additional hazards. |
| Feb 19 | Submit a report from Android and retrieve the same coordinates from PostGIS. Record the decision on emergency vehicle detection. |
| Mar 5 | Trace a candidate from camera capture to VLM response and stored severity. Replay a timeout and a rejected upload. Compare local-only and hybrid accuracy on the same labels. |
| Mar 26 | On a simulated route, warn for a minor hazard, avoid a severe hazard when a detour exists, and ignore an off-route hazard. Test alerts with camera capture disabled. |
| Apr 9 | Phone A reports a pothole and phone B receives the correct warning. Verify that repeat reports merge and expired records disappear. |
| Apr 23 | Deploy the backend and package the Android build. On held-out clear-weather footage, check ≥85% precision and ≥80% recall. Test 1,000 frames for local latency (95% within 500 ms) and cloud use (≤10%). Confirm ≥990 of 1,000 reports reach storage. Include onboarding trials with 10 first-time users. |
| Apr 26–30 | Rerun the two-phone scenario against the deployed release, archive results, rehearse, and demonstrate detection, reporting, warning, and rerouting. Apr 30 is the proposed presentation date within Quiet Week. |

**Planning assumptions.** Local masking, consent, and stationary suppression are scheduled pending the team's final scope decision. Thermal benchmarking informs a decision on adaptive sampling. The four leads can share pilot work and move an unapproved feature's time to regression testing. Sprint windows include weekends for readability. No development is planned on weekends, MLK Day, or spring break.

[Academic dates — Purdue Registrar](https://www.purdue.edu/registrar/calendars/add-drop/)
