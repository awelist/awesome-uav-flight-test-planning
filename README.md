# Awesome UAV Flight Test Planning



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/awelist/awesome) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/awelist) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/awesomelists) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/awesomelists) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/awelist) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ)

> A curated list of resources, frameworks, checklists, and methodologies for Unmanned Aerial Vehicle (UAV) flight test planning.

UAV Flight Test Planning is critical for ensuring safety, reliability, and regulatory compliance in unmanned aircraft system (UAS) operations. This list is intended for aerospace engineers, drone developers, researchers, and hobbyists involved in planning and executing UAV flight tests.

## Table of Contents

- [Guidelines & Standards](#guidelines-standards)
- [Flight Test Planning](#flight-test-planning)
- [Methodologies & Frameworks](#methodologies-frameworks)
- [Risk Assessment & Safety](#risk-assessment-safety)
- [Pre-Flight Planning & Checklists](#pre-flight-planning-checklists)
- [Simulation & Test Preparation](#simulation-test-preparation)
- [Flight Control & Ground Station Tools](#flight-control-ground-station-tools)
- [Test Instrumentation & Data Collection](#test-instrumentation-data-collection)
- [Post-Flight Analysis](#post-flight-analysis)
- [Regulatory Resources](#regulatory-resources)
  - [United States](#united-states)
  - [Canada](#canada)
  - [European Union](#european-union)
  - [International](#international)
- [Research & Testing Programs](#research-testing-programs)
- [Communities & Professional Organizations](#communities-professional-organizations)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

## Guidelines & Standards

- [ASTM F3266 - Standard Guide for Flight Test of Unmanned Aircraft Systems](https://www.astm.org/f3266-18.html) — Industry guide covering the planning and execution of UAS flight testing.
- [ICAO Manual on Remotely Piloted Aircraft Systems (RPAS)](https://store.icao.int/en/manual-on-remotely-piloted-aircraft-systems-rpas-doc-10019) — International guidance covering RPAS airworthiness, operations, command and control, detect and avoid, and safety management.
- [EASA Easy Access Rules for Unmanned Aircraft Systems](https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-unmanned-aircraft-systems) — Consolidated European UAS regulations, acceptable means of compliance, and guidance material.
- [FAA UAS Research, Development, Demonstration, and Testing](https://www.faa.gov/uas/research_development) — FAA resources covering UAS flight testing, modeling and simulation, risk assessment, and technology evaluation.
- [Flight Test Safety Committee](https://www.flighttestsafety.org/) — Professional organization promoting flight-test safety, education, and best practices.

## Flight Test Planning

- [FAA UAS Test Site Program](https://www.faa.gov/uas/programs_partnerships/test_sites) — FAA-designated facilities supporting UAS research, operational validation, safety cases, and flight testing.
- [FAA UAS Test Site Locations](https://www.faa.gov/uas/programs_partnerships/test_sites/locations) — Directory of FAA-designated UAS test sites and their testing capabilities.
- [Transport Canada Flight Reviewer’s Guide for RPAS](https://tc.canada.ca/en/aviation/publications/flight-reviewer-s-guide-pilots-remotely-piloted-aircraft-systems) — Practical guidance covering pre-flight planning, site surveys, emergency procedures, aircraft preparation, and flight exercises.
- [FAA UAS Traffic Management Field Test](https://www.faa.gov/uas/research_development/traffic_management/field_test) — Example of structured UAS field testing involving complex operations and UAS traffic management capabilities.

## Methodologies & Frameworks

- [Systematic Flight Test Planning Framework (SFTPF)](https://ieeexplore.ieee.org/document/8390592) — Structured methodology for planning UAV flight tests.
- [Specific Operations Risk Assessment (SORA)](https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-unmanned-aircraft-systems) — Risk-based methodology for evaluating UAS operations and determining appropriate mitigations and assurance requirements.
- [FAA UAS Research and Development](https://www.faa.gov/uas/research_development) — Research framework encompassing flight testing, simulation, technology evaluation, risk assessment, and data analysis.
- [Flight Test Safety Committee](https://www.flighttestsafety.org/) — Resources and professional knowledge related to flight-test risk management and safety.

## Risk Assessment & Safety

- [EASA Specific Operations Risk Assessment (SORA)](https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-unmanned-aircraft-systems?erules-id=ERULES-1963177438-24086) — Structured methodology for assessing ground and air risks associated with UAS operations.
- [Transport Canada Standard 922 - RPAS Safety Assurance](https://tc.canada.ca/en/corporate-services/acts-regulations/list-regulations/canadian-aviation-regulations-sor-96-433/standards/standard-922-rpas-safety-assurance) — Technical safety-assurance requirements for RPAS used in specified Canadian operations.
- [FAA UAS Research, Development, Demonstration, and Testing](https://www.faa.gov/uas/research_development) — Research resources addressing system safety, human factors, detect and avoid, communications, and certification.
- [ICAO Manual on Remotely Piloted Aircraft Systems](https://store.icao.int/en/manual-on-remotely-piloted-aircraft-systems-rpas-doc-10019) — International reference covering RPAS safety management and operational integration.

## Pre-Flight Planning & Checklists

- [Transport Canada Flight Reviewer’s Guide for RPAS](https://tc.canada.ca/en/aviation/publications/flight-reviewer-s-guide-pilots-remotely-piloted-aircraft-systems) — Includes practical criteria for site surveys, pre-flight planning, inspections, emergency procedures, and operational preparation.
- [UAV Coach Quadcopter Guide](https://uavcoach.com/how-to-fly-a-quadcopter-guide/) — Introductory resource covering pre-flight preparation and basic UAV operations.
- [DIY Drones](https://diydrones.com/) — Community resource containing UAV operational discussions, procedures, and historical checklist material.
- [paramc](https://github.com/mealadev/paramc) — Declarative UAV parameter compiler and CI validator for checking ArduPilot and PX4 bounds before flight tests.
- [fencec](https://github.com/mealadev/fencec) — Compiler for clipping GeoJSON no-fly zones into MAVLink geofences and onboard Lua scripts for test-range containment.

## Simulation & Test Preparation

- [PX4 Simulation](https://docs.px4.io/main/en/simulation/) — Simulation resources for testing PX4-based aircraft and flight-control configurations before physical flight.
- [PX4 Hardware-in-the-Loop Simulation](https://docs.px4.io/main/en/simulation/hitl) — Guidance for testing PX4 firmware using actual flight-controller hardware connected to a simulated aircraft.
- [ArduPilot Simulation](https://ardupilot.org/dev/docs/simulation-1.html) — Simulation resources for testing ArduPilot vehicles, missions, parameters, and control logic.
- [ArduPilot SITL](https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html) — Software-in-the-loop environment for testing ArduPilot without requiring a physical aircraft.

## Flight Control & Ground Station Tools

- [QGroundControl](https://qgroundcontrol.com/) — Ground control station supporting mission planning, vehicle configuration, telemetry, and flight monitoring.
- [Mission Planner](https://ardupilot.org/planner/) — Ground control station for planning, configuring, monitoring, and analyzing ArduPilot-based UAV operations.
- [MAVProxy](https://ardupilot.org/mavproxy/) — Command-line ground control station and developer tool for MAVLink-based UAV systems.
- [MAVLink](https://mavlink.io/) — Lightweight messaging protocol widely used for communication between UAVs, ground stations, and onboard components.
- [FlightLang](https://github.com/flightlang/flightlang) — Declarative UAV mission DSL supporting preflight checks, unit-checked parameters, and repeatable test plans.

## Test Instrumentation & Data Collection

- [PX4 Flight Logging](https://docs.px4.io/main/en/dev_log/logging.html) — Documentation for configuring and collecting PX4 flight logs.
- [ArduPilot DataFlash Logs](https://ardupilot.org/copter/docs/common-downloading-and-analyzing-data-logs-in-mission-planner.html) — Guidance for downloading and analyzing detailed flight-controller logs.
- [MAVLink Telemetry](https://mavlink.io/en/services/) — MAVLink services useful for telemetry, mission management, parameters, commands, and other test data.
- [uloghaul](https://github.com/mealadev/uloghaul) — Automated MAVLink FTP flight log downloader for PX4 and ArduPilot test sorties.

## Post-Flight Analysis

- [PX4 Flight Review](https://review.px4.io/) — Web-based visualization and analysis tool for PX4 flight logs.
- [PX4 Flight Review Log Analysis Guide](https://docs.px4.io/main/en/log/flight_review) — Guidance for interpreting PX4 Flight Review plots and identifying potential vehicle or control-system issues.
- [ArduPilot Log Analysis](https://ardupilot.org/copter/docs/common-downloading-and-analyzing-data-logs-in-mission-planner.html) — Documentation for examining flight logs using Mission Planner.
- [PlotJuggler](https://github.com/facontidavide/PlotJuggler) — Time-series visualization tool useful for inspecting telemetry and flight-test datasets.
- [flightcheck](https://github.com/mealadev/flightcheck) — Automated post-flight diagnostics for FFT vibration spikes, EKF innovations, compass-throttle correlation, and voltage sag.
- [Meala](https://github.com/mealadev/meala) — Cross-stack flight log database and telemetry normalizer for comparing multi-sortie test data.

## Regulatory Resources

### United States

- [FAA Small UAS Regulations - Part 107](https://www.faa.gov/newsroom/small-unmanned-aircraft-systems-uas-regulations-part-107) — Core U.S. operating requirements for small UAS.
- [FAA Part 107 Airspace Authorizations](https://www.faa.gov/uas/commercial_operators/part_107_airspace_authorizations) — Guidance for obtaining authorization to conduct UAS operations in controlled airspace.
- [FAA UAS Test Site Program](https://www.faa.gov/uas/programs_partnerships/test_sites) — Test infrastructure and regulatory support for advanced UAS research and flight testing.

### Canada

- [Transport Canada Drone Safety](https://tc.canada.ca/en/aviation/drone-safety) — Central portal for Canadian RPAS regulations, certification, operations, and safety guidance.
- [Transport Canada Flight Reviewer’s Guide for RPAS](https://tc.canada.ca/en/aviation/publications/flight-reviewer-s-guide-pilots-remotely-piloted-aircraft-systems) — Operational and flight-planning guidance for Canadian RPAS flight reviews.
- [Transport Canada Standard 922 - RPAS Safety Assurance](https://tc.canada.ca/en/corporate-services/acts-regulations/list-regulations/canadian-aviation-regulations-sor-96-433/standards/standard-922-rpas-safety-assurance) — Technical requirements supporting safety-assurance declarations for RPAS.

### European Union

- [EASA Civil Drones](https://www.easa.europa.eu/en/domains/civil-drones-rpas) — European regulatory information for UAS operations.
- [EASA Easy Access Rules for Unmanned Aircraft Systems](https://www.easa.europa.eu/en/document-library/easy-access-rules/easy-access-rules-unmanned-aircraft-systems) — Consolidated European UAS regulations and guidance incorporating SORA.

### International

- [ICAO Remotely Piloted Aircraft Systems](https://www.icao.int/safety/UA/Pages/Remotely-Piloted-Aircraft-Systems.aspx) — International resources supporting integration of remotely piloted aircraft into civil aviation.
- [ICAO Manual on Remotely Piloted Aircraft Systems (Doc 10019)](https://store.icao.int/en/manual-on-remotely-piloted-aircraft-systems-rpas-doc-10019) — International reference for RPAS airworthiness, operations, C2, detect and avoid, and safety management.

## Research & Testing Programs

- [FAA UAS Research and Development](https://www.faa.gov/uas/research_development) — FAA research covering UAS integration, flight testing, simulation, safety, human factors, and certification.
- [FAA UAS Test Site Program](https://www.faa.gov/uas/programs_partnerships/test_sites) — Network of designated U.S. facilities for UAS research, development, testing, and evaluation.
- [NASA Aeronautics - Unmanned Aircraft Systems](https://www.nasa.gov/aeronautics/) — NASA aeronautics research relevant to autonomous aircraft, airspace integration, and advanced aviation systems.

## Communities & Professional Organizations

- [Flight Test Safety Committee](https://www.flighttestsafety.org/) — Professional community focused on improving flight-test safety.
- [Society of Flight Test Engineers](https://www.sfte.org/) — Professional organization supporting flight-test engineering knowledge and practice.
- [AUVSI](https://www.auvsi.org/) — Industry association focused on uncrewed and autonomous systems.
- [ArduPilot Community](https://discuss.ardupilot.org/) — Technical community for ArduPilot development, configuration, testing, and flight analysis.
- [PX4 Community](https://discuss.px4.io/) — Community for PX4 development, flight testing, troubleshooting, and vehicle integration.

## Related Awesome Lists

- [Awesome Aerospace Engineering](https://github.com/awelist/awesome-aerospace-engineering)
- [Awesome Drone Engineers](https://github.com/awelist/awesome-drone-engineers)
- [Awesome Robotics](https://github.com/awelist/awesome-robotics)
- [Awesome Flight Log Analysis](https://github.com/awelist/awesome-flight-log-analysis)
- [Awesome UAV Root Cause Analysis](https://github.com/awelist/awesome-uav-root-cause-analysis)
- [Awesome UAV Autonomy](https://github.com/awelist/awesome-uav-autonomy)

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
