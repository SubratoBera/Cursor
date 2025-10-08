# Change Log

## **Install the Latest Update** <a href="#install-the-latest-update" id="install-the-latest-update"></a>

Download the latest version of the Multi-Mining App (PINGPONG App) from <https://app.pingpong.build/mining/downloads> or select "Check for Updates" in the app's Settings.

## Check for updates

***

### 2.3.0(2025-05-27)

**Features**

* Enable fully offline chat with `qwen3`, `llama3`, and `deepseek` models running directly on your device.
* Launch instantly with one click—no configuration or internet connection required.
* Preserve privacy by keeping all chat data local, without any cloud syncing.
* Store conversation history on disk for persistent context and offline continuity.

***

### 2.2.0(2025-03-14)

**Features**

* Added Nexus and Voltix AI for aggregated mining.

***

### 2.1.0(2025-03-14)

**Features**

* Filecoin-station and Golem support self-custody mode, while the PP-custody project adds the function of viewing custodied private keys.

***

### 2.0.0(2025-01-08)

**Features**

* Added rules and functionality for point calculation in PINGPONG Season 2.

**Optimization**

* Added introduction to the Multi-Mining App on the Download page.
* Enhanced interaction details for the Multi-Mining App.

***

### 1.9.3(2024-12-27)

**Features**

* Added claim, bridge, and swap functionalities for AIOZ. *(Note: Only AIOZ > 1 on a single device can be claimed.)*
* Enhanced the Management module in the Multi-Mining App with detailed information about decentralized networks, including their social media links, types, file sizes, and operational tips.

**Bug Fixes**

* Fixed an issue where new devices could not launch Raptoreum.
* Updated the images for Hemi and Dawn, resolving the following issues: inaccurate balance checks in Hemi and login errors in Dawn.

***

### 1.9.1(2024-12-17)

#### Features

* Added Rivalz Network for aggregated mining.

#### Optimization

* Enhanced the Blockmesh network operation by pre-checking whether the running device is a VPS. If the device is identified as a VPS, Blockmesh will not run.

***

### 1.8.0(2024-12-06)

**Features**

* Launched PINGPONG as an edge AI network, supporting the full use of AI agents in decentralized networks.

#### Bug Fixes <a href="#bug-fixes" id="bug-fixes"></a>

* Fixed issue where some users' Teneo and Gradient failed states could not be automatically restarted.

***

### 1.7.1(2024-11-29)

**Features**

* Integrated Gradient and Teneo networks for aggregated mining. Users are required to provide a previously registered email and password.
* AIOZ now supports switching between PP-Custody and Self-Custody. Existing users will default to Self-Custody, while new users will default to PP-Custody.&#x20;
* Added network type detection for devices, as network type will impact DePIN earnings.&#x20;

**Optimization**

* Added balance sufficiency warning for Hemi and 0G.

***

### 1.6.1(2024-11-15)

#### Optimization

* Optimized network status prompt. Before running the decentralized network, the system will check if the relevant container images exist locally. Added a "stop" state for non-existent images, requiring the user to manually start them.

***

### 1.6.0(2024-11-07)

#### Features

* Added Witness Chain network for aggregated mining.

#### Optimization

* Implemented automated removal of inactive DePIN network images.

***

### 1.5.0(2024-10-30)

#### Features

* Launched the Halloween-themed version of the Multi-Mining App.

#### Optimization

* Enhanced abnormal state notifications for better clarity and response.
* Updated detection algorithms for improved DAWN network monitoring.

***

### 1.4.0(2024-09-30)

#### Features

* Added Soneium and Hemi networks for aggregated mining. &#x20;
* Supported running different modes of Nesa based on the GPU type of the device. &#x20;

**Optimization**

* Increased the success rate of operating DAWN by enhancing verification accuracy.
* Resolved the Nesa port conflict issue.
* Updated BlockMesh version.

***

### 1.3.2(2024-09-24)

#### Optimization

* Optimized the prompt to log in again when there is a network issue.
* Updated BlockMesh image version.&#x20;

***

### 1.3.1(2024-09-15)

#### Bug Fixes <a href="#bug-fixes" id="bug-fixes"></a>

* Fixed the error messages reported by some users while running Nesa to maintain normal running of Nesa.

***

### 1.3.0(2024-09-13) <a href="#id-1.3.0-2024-09-13" id="id-1.3.0-2024-09-13"></a>

#### Features <a href="#features" id="features"></a>

* Integrated Nesa network for multi-mining.
* Updated 0G storage node to v0.5.1.
* Updated the Dawn image to prevent login failures by improving captcha.
* Added an auto-restart logic to handle Titan runtime issues effectively.

***

### 1.1.0(2024-08-30) <a href="#id-1.1.0-2024-08-30" id="id-1.1.0-2024-08-30"></a>

#### Features <a href="#features-1" id="features-1"></a>

* Improved the Docker download and detection process.

#### Optimization <a href="#optimization" id="optimization"></a>

* Updated BlockMesh and DAWN versions.
* Improved the display of account information after login.
* Optimized BlockMesh Image.
* Optimized UI & UX.

#### Bug Fixes <a href="#bug-fixes" id="bug-fixes"></a>

* Fixed a login issue affecting some users.

***

### 1.0.0(2024-08-22) <a href="#id-1.0.0-2024-08-22" id="id-1.0.0-2024-08-22"></a>

#### Features <a href="#features-2" id="features-2"></a>

* Upgraded the Multi-Mining App for a one-click mining experience.
* Upgraded the product's login method and account system.
* Integrated PINGPONG Multi-Mining App with DePINFi Money Market to provide full functionality on the web.
* Launched the Genesis Campaign and referral program.
* Supported automatic version updates without the need for manual restart.

#### Optimization <a href="#optimization-1" id="optimization-1"></a>

* Improved mining performance through enhanced scheduling logic.
* Improved stability for BlockMesh and DAWN.
* Updated the 0G version.
* Optimized UI & UX.

#### Bug Fixes <a href="#bug-fixes-1" id="bug-fixes-1"></a>

* Fixed an issue that prevented some users from running BlockMesh.

***

### 0.5.0(2024-08-16) <a href="#id-0.5.0-2024-08-16" id="id-0.5.0-2024-08-16"></a>

#### Features <a href="#features-3" id="features-3"></a>

* Added Titan3 and Dawn networks for aggregated mining.

#### Optimization <a href="#optimization-2" id="optimization-2"></a>

* Optimized Grass's stability with automatic reconnection logic for failures.
* Optimized the 'info' command output format on the Linux version.
* Improved stability in BlockMesh by updating the checking logic.
* Reduced disk space requirements for Grass.
* Optimized UI & UX.

#### Bug Fixes <a href="#bug-fixes-2" id="bug-fixes-2"></a>

* Restored the claim function for Titan.
* Fixed an issue preventing some users from interacting with BlockMesh.

***

### 0.4.4(2024-08-12) <a href="#id-0.4.4-2024-08-12" id="id-0.4.4-2024-08-12"></a>

#### Optimization <a href="#optimization-3" id="optimization-3"></a>

* Added BlockMesh for aggregated mining.
* Optimized the process of running the Grass network for CLI users.
* Optimized resource management under the mining priority strategy.

***

### 0.4.3(2024-07-23) <a href="#id-0.4.3-2024-07-23" id="id-0.4.3-2024-07-23"></a>

#### Optimization <a href="#optimization-4" id="optimization-4"></a>

* Added the guidance for error prompts in the Aggregated & Dynamic App.

#### Bug Fixes <a href="#bug-fixes-3" id="bug-fixes-3"></a>

* Fixed the issue where the Raptoreum status was always showing as "Starting".

***

### 0.4.2(2024-07-22) <a href="#id-0.4.2-2024-07-22" id="id-0.4.2-2024-07-22"></a>

#### Optimization <a href="#optimization-5" id="optimization-5"></a>

* Added support for Titan2 claims.
* Added operational status for unsupported decentralized networks.
* Added prompt messages for the unconventional status of the decentralized networks for the client.
* Updated the running of the 0G network according to the official rules of 0G.
* Optimized the configuration process for the self-custody project, no longer requiring PINGPONG to be started first.
* Optimized UI & UX.

***

### 0.4.1(2024-07-05) <a href="#id-0.4.1-2024-07-05" id="id-0.4.1-2024-07-05"></a>

#### Optimization <a href="#optimization-6" id="optimization-6"></a>

* Added the operational status for unsupported decentralized networks.
* Added error message prompts for abnormal states.
* Optimized UI & UX.
* Optimized the self-custody info configuration process for Linux users.
* Added support for Titan network claims.

#### Bug Fixes <a href="#bug-fixes-4" id="bug-fixes-4"></a>

* Fixed the issue where PINGPONG needed to be restarted for the AIOZ private key to take effect after the second configuration.
* Fixed an issue where the Dashboard retrieves Device data slowly due to single-process tasks.

***

### 0.4.0(2024-07-01) <a href="#id-0.4.0-2024-07-01" id="id-0.4.0-2024-07-01"></a>

#### Features <a href="#features-4" id="features-4"></a>

* Added 0G, Grass, and Filecoin station for aggregated mining.
* Added pp-custody and self-custody options for managing funds & rewards.
* Enhanced security by providing a self-custody option, in which data is encrypted and stored locally on the user's device.
* Added support for user-defined start/stop of networks.
* Added support for viewing and managing funds and rewards in PINGPONG desktop app.
* Added wallet login method.
* Added support for automatic upgrades of DePIN networks.
* Allowed dynamic selection of DePIN networking mining combinations based on user preferences and device performance.

#### Optimization <a href="#optimization-7" id="optimization-7"></a>

* Optimized the underlying system for scalability, for speeding up the integration process of new networks.
* Replaced Device ID with Device Key, which can be regenerated for improved user security and privacy.
* Implemented PINGPONG's unique security protocol to secure all data transmissions.
* Upgraded overall architecture for smoother user access.
* Reduced data content to accelerate data transmission.
* Removed MASQ from network options.
* Optimized UI/UX.

#### Bug Fixes <a href="#bug-fixes-5" id="bug-fixes-5"></a>

* Fixed an issue with RTM where some users' earnings were not displayed correctly.

***

### 0.3.0 (2024-06-07) <a href="#id-0.3.0-2024-06-07" id="id-0.3.0-2024-06-07"></a>

#### Optimization <a href="#optimization-8" id="optimization-8"></a>

* Upgraded UI & UX of the PINGPONG App.
* Added feature for checking DePIN networks' status and restarting failed DePIN networks in the PINGPONG App.
* Added feature for monitoring system resource usage in the PINGPONG App.
* Improved error prompts to better guide users' next steps.

#### Bug Fixes <a href="#bug-fixes-6" id="bug-fixes-6"></a>

* Fixed the issue where the status of RTM network is shown as failed due to incorrect log analysis.

***

### 0.2.3 (2024-05-17) <a href="#id-0.2.3-2024-05-17" id="id-0.2.3-2024-05-17"></a>

#### Optimization <a href="#optimization-9" id="optimization-9"></a>

* Improved PINGPONG startup with a retry logic to address occasional aioz startup failures.
* Added retry logic to Titan to reduce the need for restarting the PINGPONG App when Titan fails to run properly.
* Updated the RTM Asia mining pool address to a more stable one.
* Improved the stability and accuracy of data synchronization between the dashboard and the PINGPONG App.

#### Bug Fixes <a href="#bug-fixes-7" id="bug-fixes-7"></a>

* Fixed an issue where new device IDs could not join the Titan network.
* Fixed an issue where GPU information could not be retrieved on some devices, causing PINGPONG to fail to start.

***

### 0.2.2 (2024-04-30) <a href="#id-0.2.2-2024-04-30" id="id-0.2.2-2024-04-30"></a>

#### **Optimization** <a href="#optimization-10" id="optimization-10"></a>

* Added filtering and sorting functions for the Device list.
* Included prompt messages during DePIN network startup.
* Optimized page information display during backend requests.

#### **Bug Fixes** <a href="#bug-fixes-8" id="bug-fixes-8"></a>

* Ensured compatibility with the latest version of Docker Desktop, fixing error reporting during version checks.
* Fixed issues with Raptoreum encountering errors during startup.

***

### 0.2.1 (2024-04-26) <a href="#id-0.2.1-2024-04-26" id="id-0.2.1-2024-04-26"></a>

#### Optimization <a href="#optimization-11" id="optimization-11"></a>

* Optimized prompts regarding DePIN error status.
* Improved status notifications during the DePIN startup process.
* Enhanced mining stats presentation.

#### Bug Fixes <a href="#bug-fixes-9" id="bug-fixes-9"></a>

* Fixed error messages that occur during the DePIN startup process.
* Fixed styling of the hint messages.

***

### 0.2.0 (2024-04-24) <a href="#id-0.2.0-2024-04-24" id="id-0.2.0-2024-04-24"></a>

#### New Features <a href="#new-features" id="new-features"></a>

* Added logic for indicating exact DePIN network status.
* Added more machine compatibility for launching DePIN projects based on the device and operating system conditions.
* Added functionality to edit existing devices, allowing changes to mining strategies and editing of device names.
* Added operational time tracking for each device.
* Optimized DePIN earnings data presentation.
* Added more detailed log information.
* Added KVM detection.

#### Bug Fixes & Optimization <a href="#bug-fixes-and-optimization" id="bug-fixes-and-optimization"></a>

* Fixed the issue where some devices could not run Golem.
* Fixed the issue where the container did not exit normally after stopping PINGPONG.
* Updated Titan network earnings due to their testnet upgrade.

***

### 0.1.7 (2024-04-16) <a href="#id-0.1.7-2024-04-16" id="id-0.1.7-2024-04-16"></a>

#### Optimization <a href="#optimization-12" id="optimization-12"></a>

* Added retry logic for AIOZ startup to ensure smooth project operation.
* Added retry logic for Titan startup to ensure smooth project operation.
* Updated DePIN project startup error retrieval logic for more accurate status reporting.
* Tune\_config generated by Raptoreum can now persist in the manager, eliminating the need to wait 1-3 hours on the next startup.

#### Bug Fixes <a href="#bug-fixes-10" id="bug-fixes-10"></a>

* Fixed the serialization issue in income retrieval that resulted in displaying zero income.
* Fixed the issue where stopping all DePIN containers did not exit properly.
* Resolved the bug causing Masq to panic due to startup timeout.
