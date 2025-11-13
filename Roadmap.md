```mermaid
gantt
    title Cybersecurity & Cloud Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    section Security Foundation
    Security+                :done,    sec1, 2025-11-15, 2026-01-15
    section Networking
    CCNA                     :active,  net1, 2026-01-16, 2026-05-15
    CCNP Security            :         net2, 2027-01-01, 2027-08-31
    section Cloud
    AWS SA Associate         :         aws1, 2026-05-16, 2026-07-15
    AWS Advanced Networking  :         aws2, 2026-07-16, 2026-10-15
    AWS Security Specialty   :         aws3, 2026-10-16, 2027-01-15
    section Skills
    Python Fundamentals      :active,  py1, 2025-11-15, 2026-02-15
    Python Intermediate      :         py2, 2026-02-16, 2026-06-15
    Linux Essentials         :active,  lin1, 2025-11-15, 2026-03-15
    Bash Scripting           :         bash1,2026-03-16, 2026-05-15






```mermaid
gantt
    title Accelerated Cybersecurity & Cloud Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    %% Phase 1: Security+ + Linux/Bash
    section Security Foundation
    Security+                :done,    sec1, 2025-11-15, 2025-12-05
    section Skills
    Linux Essentials         :active,  lin1, 2025-11-15, 2026-01-15
    Bash Scripting           :         bash1,2026-01-16, 2026-02-15

    %% Phase 2: CCNA + Python Fundamentals
    section Networking
    CCNA                     :active,  net1, 2025-12-06, 2026-02-15
    section Skills
    Python Fundamentals      :active,  py1, 2025-12-06, 2026-01-15

    %% Phase 3: AWS SA + Python Intermediate
    section Cloud
    AWS SA Associate         :         aws1, 2026-02-16, 2026-03-31
    section Skills
    Python Intermediate      :         py2, 2026-01-16, 2026-03-31

    %% Phase 4: AWS Advanced Networking
    section Cloud
    AWS Advanced Networking  :         aws2, 2026-04-01, 2026-05-15

    %% Phase 5: AWS Security Specialty
    section Cloud
    AWS Security Specialty   :         aws3, 2026-05-16, 2026-06-30

    %% Phase 6: CCNP Security
    section Networking
    CCNP Security            :         net2, 2026-07-01, 2026-10-15

    %% Milestones
    milestone Security+ Complete        :milestone, m1, 2025-12-05, 0d
    milestone CCNA Complete             :milestone, m2, 2026-02-15, 0d
    milestone AWS SA Complete           :milestone, m3, 2026-03-31, 0d
    milestone AWS Networking Complete   :milestone, m4, 2026-05-15, 0d
    milestone AWS Security Complete     :milestone, m5, 2026-06-30, 0d
    milestone CCNP Security Complete    :milestone, m6, 2026-10-15, 0d