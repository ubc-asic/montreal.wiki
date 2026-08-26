Welcome to the Montréal wiki!
=============================

Access onboarding docs at: [General Onboarding](General-Onboarding)

Documentation on Project Montréal: [Project Montréal](Project-Montreal)

Roadmap
-------

```mermaid
gantt
    title Montréal SoC — Tapeout A0 Roadmap
    dateFormat YYYY-MM-DD
    section Specification
        Specification                       :active, spec, 2026-05-01, 2026-09-15
        spec-freeze                         :milestone, spec-freeze, 2026-09-15, 0d
    section RTL
        Register file                       :done, regfile, 2026-05-01, 2026-06-15
        Datapath                            :active, datapath, after rf-dv, 2026-10-01
        Instruction control                 :inst, after datapath, 2026-10-15
        Control unit                        :active, control, 2026-08-15, 2026-09-15
        System                              :sys, after control, 2026-10-15
        SPI controller                      :active, spi, 2026-08-15, 2026-09-15
        UART controller                     :active, uart, 2026-08-15, 2026-10-01
        Integration                         :crit, integration, after rtl-100, 45d
        rtl-50                              :milestone, rtl-50, 2026-09-15, 0d
        rtl-100                             :milestone, rtl-100, 2026-10-15, 0d
    section Verification
        Register file verification          :done, rf-dv, after regfile, 15d
        Datapath verification               :active, dp-dv, 2026-08-01, 2026-10-31
        Instruction control verification    :inst-dv, after inst, 10d
        Control and system verification     :ctrl-sys-dv, after inst-dv, 15d
        SPI verification                    :spi-dv, after spi, 30d
        UART verification                   :uart-dv, after spi-dv, 15d
        Full system verification            :full-dv, after integration, 2026-12-31
        rtl-freeze                          :milestone, rtl-freeze, 2026-12-31, 0d
    section Signoff
        sta-signoff                         :milestone, sta-signoff, 2027-01-31, 0d
        power-signoff                       :milestone, power-signoff, 2027-01-31, 0d
        rtl-tapeout-sub                     :milestone, rtl-tapeout-sub, 2027-03-31, 0d
```
