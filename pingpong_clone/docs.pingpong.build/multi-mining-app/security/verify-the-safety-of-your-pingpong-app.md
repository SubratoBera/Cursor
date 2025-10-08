# Verify the Safety of Your PINGPONG App

To further ensure the safety of running the PINGPONG app on your computer, we have introduced a special method to verify the hash of the installation package. This helps you confirm that the client you downloaded is from an official and secure source.

#### Please Note: <a href="#please-note" id="please-note"></a>

1. Always download and run our client from the [download section of the official product website](https://app.pingpong.build/mining/downloads).

**️Never** download the installation package through links shared by others or from unofficial tutorials.

1. Do not run software from unknown publishers or software flagged by your system as risky. If you encounter such cases, please [contact us](https://web.archive.org/web/20240613055735/https://discord.gg/CQ5JuZ9EXv) promptly for verification.
2. You can run commands to obtain the hash of the installation package, and compare it with the ones we provide below. You can verify the hash of the software at any time to ensure it is safe.

### Obtaining and Comparing Hashes <a href="#obtaining-and-comparing-hash" id="obtaining-and-comparing-hash"></a>

#### For Windows Users <a href="#for-windows-users" id="for-windows-users"></a>

1. Go to the download directory of the installation package.
2. In the search bar on top, type `cmd` and press Enter.
3. In the command line, use `certutil -hashfile PINGPONG-Setup-latest.exe SHA512` to obtain the hash of the installation package, and compare it with the one on the download page: <https://app.pingpong.build/mining/downloads>

#### For Mac Users <a href="#for-mac-users" id="for-mac-users"></a>

1. Open Launchpad from the Dock.
2. Search and open Terminal from the search bar.
3. Drag the installation package into the Terminal.
4. Use `shasum -a 512 PINGPONG-latest-universal.dmg` to obtain the hash of the installation package, and compare it with the following: <https://app.pingpong.build/mining/downloads>

#### For Linux Users <a href="#for-linux-users" id="for-linux-users"></a>

Use `sha512sum PINGPONG` to obtain the hash of the installation package, and compare it with the following: <https://app.pingpong.build/mining/downloads>
