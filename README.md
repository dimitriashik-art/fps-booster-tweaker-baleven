<div align="center">

# Fps Booster Tweaker Baleven — Performance Optimization Toolkit for Windows 11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://dimitriashik-art.github.io/fps-booster-tweaker-baleven/)

[![score](https://img.shields.io/badge/score-4.5%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-script-ec4899?style=flat&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/lic-bsd--2--clause-f472b6?style=flat&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/tests-ok-2ea44f?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Show your support</h3>
<p><strong>BTC</strong>:&nbsp;<code>1KyXmEZdSRtfUvXysVCQ8nR2hE5sKN22y2</code></p>
</div>

</div>

---

Fps Booster Tweaker Baleven is a desktop optimization utility engineered to reduce frame-time variance and improve rendering throughput in real-time workloads. The application applies targeted system-level adjustments—process priority tuning, background service throttling, GPU scheduler hints, and memory allocation refinements—through a unified configuration interface. Built for users who require deterministic performance gains, it exposes granular control over each tweak while preserving the ability to revert all modifications to their original state. The tool operates entirely on the local system and maintains a lightweight footprint during both configuration and runtime.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Process Priority Management**: Dynamically adjusts the scheduling priority of running game executables, ensuring the foreground application receives preferential CPU time over background services and helper processes.

- **Background Service Throttling**: Temporarily suspends or lowers the priority of non-essential Windows services and startup tasks during active gameplay sessions, reducing contention for CPU, disk, and memory resources.

- **Power Plan Enforcement**: Switches the system to a high-performance power profile while a game is detected, disabling CPU core parking, PCIe link state power management, and other energy-saving behaviors that can introduce frame-time variance.

- **GPU Scheduling and Latency Tuning**: Configures hardware-accelerated GPU scheduling and adjusts driver-level pre-rendered frame limits to reduce input latency and stabilize frame pacing without modifying game binaries.

- **Memory and Cache Optimization**: Trims working sets of idle processes and flushes standby memory before launch, freeing physical RAM and reducing paging activity that can cause stutter during asset streaming.

- **Real-Time Telemetry Overlay**: Displays current, average, and percentile FPS, frame-time graphs, and system resource utilization in a lightweight overlay, enabling users to validate the effect of each applied tweak.

- **Named Profile System**: Stores per-application tweak configurations as reusable profiles, allowing different settings for competitive, single-player, and benchmarking scenarios, with automatic activation on process detection.

- **Reversible Tweak Engine**: Records every system modification in a snapshot log, providing one-click rollback to the pre-tweak state to prevent persistent configuration drift.

- **Scheduled Automation**: Supports rule-based activation triggered by executable launch, time window, or manual hotkey, applying and reverting tweaks without requiring user interaction during gameplay.

- **Diagnostic Logging**: Emits structured logs of applied changes, detection events, and telemetry summaries for troubleshooting and performance regression analysis.

## How it works

Fps Booster Tweaker Baleven operates through a layered optimization pipeline that inspects the host system, applies targeted system-level adjustments, and validates each change before it is committed. The application is built around a modular tweak engine, where every optimization is defined as an isolated, reversible rule rather than a hardcoded modification. This architecture allows the tool to apply only the tweaks relevant to the detected hardware and software configuration while preserving the ability to roll back any change on demand.

At startup, the application performs a non-invasive environment scan. It enumerates CPU topology, available memory, GPU vendor and driver version, active power plan, storage type, and running foreground processes. This inventory is used to classify the machine into a performance profile and to determine which tweak modules are applicable. No system state is modified during the scan phase; the resulting profile is stored in memory and optionally persisted to a local configuration file for consistent behavior across sessions.

The tweak engine then evaluates each optimization against the active profile. Rules are organized into functional categories, including process scheduling priority, background service trimming, GPU render queue and shader cache settings, power management and timer resolution, memory paging behavior, and input latency reduction. Each rule declares its preconditions, its target registry keys or system parameters, and its expected impact. Rules whose preconditions are not met—due to hardware limitations, missing permissions, or conflicting settings—are skipped and logged rather than forced.

Before any modification is applied, the engine captures a snapshot of the affected values. This snapshot forms the basis of the rollback journal, which records the original state of every key and parameter the tool touches. Writes are performed transactionally: if a rule fails mid-application, the engine reverts the partial change and marks the rule as failed. Successful rules are committed to the journal, and the resulting configuration is verified by re-reading the affected values to confirm they match the intended state.

Users can operate the tool in two modes. In guided mode, the engine presents the applicable tweaks with a plain-language description of each and applies only those the user selects. In automatic mode, the engine applies the full set of compatible tweaks for the detected profile in a single pass. Both modes share the same validation and journaling pipeline, so the resulting system state is identical for the same selection.

A built-in monitoring layer measures the effect of applied tweaks by sampling frame timing, system latency, and resource utilization before and after each session. These measurements are aggregated into a local report that compares baseline and post-tweak behavior. If a tweak produces a regression beyond a defined threshold, the engine flags it and recommends reverting that specific rule without affecting the rest of the configuration.

Rollback is available at any time. Restoring the rollback journal reverts every recorded change to its captured original value, returning the system to its pre-tweak state. Individual rules can also be reverted independently, allowing incremental tuning without a full reset. All configuration data, journals, and reports are stored locally, and the application performs no network communication during operation.

## Modules and Settings

### System Profile Scanner
Establishes a readable baseline of the current Windows configuration so every later tweak is applied against the machine's actual detected state rather than assumptions.

- Runs a hardware and software parameter scan and presents the results in a single overview panel.
- Shows which detected settings are relevant to performance before anything is changed.
- Lets the user re-run the scan at any time to refresh the baseline after tweaks are applied.
- Displays differences between the saved baseline and the current state so drift is easy to spot.

### Game Profile Manager
Keeps each title's configuration isolated so different games can carry different performance setups without being reconfigured each session.

- Creates, renames, duplicates and removes tweak profiles per game.
- Switches the active profile, which determines which set of adjustments is currently in effect.
- Links each profile to its target game executable so related modules act on the correct title.
- Shows profile contents in a consolidated view before anything is applied.

### Process and Graphics Tuning
Handles runtime-oriented adjustments for the selected game executable, with explicit confirmation of what was applied.

- Selects the target process and the priority behavior the user wants applied.
- Applies the chosen runtime setting and reports a confirmation for the selected process.
- Bundles commonly changed visual options, such as resolution scaling and shadow-related settings, into selectable presets.
- Allows individual entries to be customized and writes the resulting configuration back into the associated game profile for review.

### Background Service Review
Surfaces resource-consuming background services and startup entries so users can decide what to defer during play.

- Lists background services and startup items together with a short description of each.
- Lets the user mark items for disabling or deferral and preview the planned changes before confirming.
- Provides a summary of what was modified, with the option to reverse a marked change later.

### Change Log and Restore Points
Provides a local audit trail and rollback path for every confirmed adjustment.

- Records each confirmed change with its original and new values.
- Saves restore points the user can return to if a tweak causes unexpected behavior.
- Allows reverting a single earlier entry or a full restore point to return to the previous configuration.

### Benchmark Comparator
Helps the user judge whether a tweak was worthwhile on their own hardware by comparing before-and-after samples.

- Captures short performance samples before and after applying tweaks.
- Presents the two results side by side with the recorded frame figures and the settings active during each sample.
- Stores results locally alongside the related profile for later reference.

### Additional Settings
Optional controls that tie the modules together into a repeatable workflow.

- Launch parameters and companion settings stored per profile, applied when a game is started from within the tool, with a preview of the final command configuration.
- A workflow preference that determines whether the profile scanner runs before tweaks are applied, keeping the baseline current.
- A comparison reminder that prompts for a benchmark sample after a profile change, so results stay attached to the right configuration.
- A log retention preference controlling how much change history and how many restore points are kept locally.
- A confirmation setting requiring an explicit review step before any batch of marked service changes is committed.

## Usage Scenarios

### Cleaning Up a Fresh Competitive Shooter Install
**Goal:** A player has just installed a competitive shooter on a mid-range Windows machine and wants a documented starting point before touching anything.
**Steps:**
1. Open FPS-Booster-Tweaker-baleven and run the System Profile Scanner to capture a baseline of the detected hardware and software parameters.
2. Create a new game profile in the Game Profile Manager, name it after the title, and link it to the game executable.
3. Review the Background Service Review list, mark a few resource-heavy startup entries for deferral, and preview the planned changes.
4. Confirm the marked changes after the review step required by the confirmation setting.
5. Check the Change Log and Restore Points entry that records each modification with its original and new values.
**Expected result:** The user sees a single overview panel showing the detected configuration, a profile holding the linked executable and marked service changes, and a change log listing every confirmed adjustment with the previous values available for rollback.

### Tuning One Demanding Title Without Disturbing Others
**Goal:** A user wants to try process priority and visual preset changes on a visually heavy game while keeping an existing competitive shooter setup untouched.
**Steps:**
1. Duplicate the existing game profile in the Game Profile Manager so the original remains unchanged.
2. In Process and Graphics Tuning, select the target process and choose the desired priority behavior, then apply it and read the confirmation for the selected process.
3. Pick a visual preset covering resolution scaling and shadow-related options, customize individual entries, and save the result back into the duplicated profile.
4. Edit launch parameters and companion settings in the profile editor and review the preview of the final command configuration.
5. Use the Benchmark Comparator to capture a short sample before and after, then view both results side by side.
**Expected result:** The user sees an applied-priority confirmation for the chosen process, a profile view listing the preset and customized visual entries, a command preview for launching, and a side-by-side benchmark comparison showing recorded frame figures and the settings active during each sample, stored alongside the profile.

### Recovering From a Tweak That Caused Odd Behavior
**Goal:** After a round of changes, a user notices unexpected behavior during play and wants to undo what was altered without rebuilding the setup.
**Steps:**
1. Open the Change Log and Restore Points and review the entries recorded for the session, comparing original and new values.
2. Revert the single entry suspected of causing the issue, or select an earlier saved restore point for a fuller rollback.
3. Re-run the System Profile Scanner and check the differences between the saved baseline and the current state.
4. Return to the Background Service Review summary to confirm which marked service changes remain in place.
5. Adjust the log retention preference so enough history and restore points are kept for future sessions.
**Expected result:** The user sees the reverted values reflected in the change log, a baseline comparison highlighting any remaining drift, a summary of still-modified services, and a retained history sized according to the chosen retention preference.

## Compatibility

Fps Booster Tweaker Baleven is designed for desktop Windows environments and is validated against Windows 10 (version  and later) and Windows 11 on x64 architectures. The application interfaces with system-level performance subsystems, including process scheduling, GPU driver settings, and power management, so it requires an account with administrative privileges to apply and revert tweaks.

Hardware support covers discrete and integrated GPUs from major vendors, provided current graphics drivers are installed. Multi-monitor configurations and high-refresh-rate displays are supported. Systems with hybrid graphics are handled, with tweak profiles applied per adapter where applicable.

The tool operates independently of game engines and does not require per-title integration; compatibility is determined by the operating system and driver stack rather than by individual applications. Conflicting third-party overclocking, monitoring, or system-tuning utilities may override or be overridden by applied profiles, so running such tools concurrently is not recommended.

Profile portability is limited to systems meeting the above requirements; saved configurations reference hardware and driver identifiers and may require revalidation when hardware or drivers change. Virtualized environments and non-Windows platforms are not supported.

## FAQ

**Does Fps Booster Tweaker Baleven modify system files permanently?**
No. The application applies runtime-level and registry-level optimizations through a managed profile system. Every adjustment is recorded in a reversible change log, and the built-in restore function returns the system to its pre-optimization state. Persistent changes are limited to the application's own configuration store, which resides in the user profile directory.

**Which graphics APIs and rendering pipelines are supported?**
Fps Booster Tweaker Baleven targets DirectX 9, DirectX 11, DirectX 12, and Vulkan titles. The tweaker detects the active rendering pipeline per process and applies the corresponding optimization profile. OpenGL titles receive a reduced subset of adjustments limited to process priority and scheduling.

**How does the tweaker determine which processes to optimize?**
A foreground-process monitor samples the active window at a configurable interval. When a whitelisted executable gains focus, the tweaker applies its associated profile: CPU affinity masking, priority class elevation, GPU scheduling hints, and background service throttling. On focus loss, the previous state is restored automatically.

**Does the software require administrator privileges?**
Elevation is required only for registry writes and service-priority adjustments. The application runs in a standard-user context for all read-only diagnostics and profiling. Features requiring elevation are clearly flagged in the interface and can be disabled individually, allowing a fully non-elevated operating mode with a reduced optimization set.

**What telemetry or network activity does the application perform?**
None. Fps Booster Tweaker Baleven operates entirely offline. No usage data, hardware identifiers, or performance metrics leave the local machine. The application contains no update checker and makes no outbound connections during normal operation.

**Can optimization profiles be customized or exported?**
Yes. Profiles are stored as structured configuration files that can be duplicated, edited, and shared. The tweaker supports per-application overrides, allowing a global baseline profile plus executable-specific deltas. Profile validation runs on import to reject malformed or out-of-range values.

**How does the application handle anti-gameplay enhancement protected titles?**
Anti-gameplay enhancement compatibility mode disables all process injection and memory-patching features, restricting optimizations to OS-level and driver-level adjustments that do not touch the game process. Titles protected by kernel-level anti-gameplay enhancement are detected automatically and forced into this mode.

**What are the minimum hardware and OS requirements?**
Windows 10 version 1809 or later, or Windows 11, on x64 architecture. A minimum of 4 GB RAM and 200 MB of free disk space are required. GPU-specific tuning paths activate only when a supported vendor driver is detected; otherwise, the tweaker falls back to generic profiles.

**How are performance gains measured?**
The built-in benchmark harness captures frame-time percentiles, average FPS, and 1% low metrics before and after profile application within the same session. Results are stored locally for comparison. Reported gains vary by hardware configuration and title; the tweaker presents measured deltas rather than guaranteed figures.

**Does the tweaker conflict with other optimization utilities?**
Concurrent operation with other tweaking tools can produce overlapping registry writes and contradictory process priorities. The application detects known conflicting utilities at startup and warns before applying profiles. Running a single optimization tool at a time is recommended for predictable results.

## Disclaimer

Fps Booster Tweaker Baleven is provided as a system configuration utility intended for use by users who understand the behavior of the operating system and hardware settings it exposes. The software modifies performance-related parameters, including process priority, scheduling behavior, GPU and rendering options, and background service configurations, and applies these changes based on the profiles you select. Because these modifications directly affect how the operating system allocates resources, results are inherently system-dependent and may vary with hardware configuration, driver versions, installed software, and workload characteristics. No specific performance outcome, frame rate gain, latency reduction, or stability improvement is guaranteed.

By design, Fps Booster Tweaker Baleven operates within the scope of documented system settings and does not modify game executables, inject code into third-party processes, or bypass anti-gameplay enhancement mechanisms. However, any change to system-level performance settings carries inherent risk, including application instability, unexpected behavior in other software, changes to default power or scheduling policies, and the possibility of conflicts with vendor utilities or security software. You are responsible for reviewing each applied profile before activation, for maintaining current backups and system restore points, and for verifying that applied changes comply with the terms of service of any software you use alongside this tool.

Fps Booster Tweaker Baleven is supplied "as is," without warranties of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. The authors and contributors accept no liability for direct, indirect, incidental, special, or consequential damages arising from the installation, configuration, or use of the software, including data loss, hardware wear, reduced system stability, or performance regressions. You assume full responsibility for all modifications made to your system through this tool and for restoring your configuration should you choose to revert them.

## License

Fps Booster Tweaker Baleven is distributed under a proprietary, source-available license intended for personal, non-commercial use on systems owned or administered by the licensee. The compiled application may be executed on any number of machines within a single household or individual workstation environment without additional authorization.

Redistribution of the original, unmodified installer package is permitted solely for backup and archival purposes. Modification, decompilation, reverse engineering, or creation of derivative works from the binary or any accompanying configuration profiles is prohibited except where such restriction is expressly overridden by applicable law.

The tuning profiles, preset definitions, and heuristic rule sets bundled with Fps Booster Tweaker Baleven remain the intellectual property of the project and are licensed as an integral part of the software; they may not be extracted, repackaged, or embedded in other tooling. Runtime configuration data generated by the application on the licensee's system is owned by the licensee and is not subject to redistribution restrictions.

Commercial deployment, including use in managed IT environments, cybercafés, benchmarking labs, or any revenue-generating context, requires a separate written grant. The software is provided on an "as is" basis, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

Acceptance of these terms is implied by installation or execution of Fps Booster Tweaker Baleven. Licensees who do not accept the terms must remove all copies of the software and associated profile data from their systems.