# Configuration Guide

0G Configuration Guide

**Step 1: Get an account in MetaMask for the 0G faucet. It will be used to run 0G and receive rewards.**

**Step 2: Visit the 0G faucet website (**[**https://faucet.0g.ai/**](https://web.archive.org/web/20240908141213/https://faucet.0g.ai/)**), and enter your account address.**

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2F4O7VgiCSTUKZKEErHcJM%2FGroup%201912056005%20(1).png?alt=media&#x26;token=517d9779-359a-46ec-ae4e-b1657c100023" alt=""><figcaption></figcaption></figure>

**Step 3: Request an AOGI token and wait for the faucet to succeed.**

**Step 4: Export the private key of this account (**[**refer to MetaMask's support for instructions**](https://web.archive.org/web/20240908141213/https://support.metamask.io/managing-my-wallet/secret-recovery-phrase-and-private-keys/how-to-export-an-accounts-private-key/)**).**

**Step 5: Enter the key to complete the configuration and start.**

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2ForXcbwHt62ueBXPbBX45%2FGroup%201912056006%20(1)%20(1).png?alt=media&#x26;token=717d483b-682f-43c4-867e-a228969e83bf" alt=""><figcaption></figcaption></figure>

**For general users:**

* Enter the private key into the Multi-Mining App's configuration field (the private key will be used to operate entirely locally, and will never be transmitted over the public networks).
* Click on the “Confirm” button to start mining 0G.

**For command line users:**

* Configure the key you obtained using the following command.

```
./PINGPONG config set --0g=***
./PINGPONG stop --depins=0g
./PINGPONG start --depins=0g
```

### AIOZ Configuration Guide <a href="#aioz-configuration-guide" id="aioz-configuration-guide"></a>

**Step 1: Follow the** [**AIOZ official guide**](https://docs.aioz.network/aioz-depin/aioz-nodes/cli-node) **to generate a new mnemonic phrase and private key.**

**Step 2: Copy the key value from the "priv\_key" field in the command response. Ensure you store this data securely.**

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2FaUQB5Aqs7hjWAKr9W1KL%2FGroup%201912056007%20(2).png?alt=media&#x26;token=83f1cc95-26b9-4057-8de4-25fc6ecf179d" alt=""><figcaption></figcaption></figure>

**Step 3: Enter the key to complete the configuration and start.**

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2F04j0P1thdLhelASkRclX%2FGroup%201912056008%20(2).png?alt=media&#x26;token=1e58a04f-f83a-43e6-82c0-115e577e3708" alt=""><figcaption></figcaption></figure>

**For general users:**

* Enter this key into the Multi-Mining App's configuration field (the private key will be used to operate entirely locally, and will never be transmitted among the public networks).
* Click on the “Confirm” button to start mining AIOZ.

**For command line users:**

* **Configure the key you obtained using the following command.**

```
./PINGPONG config set --aioz=***
./PINGPONG stop --depins=aioz
./PINGPONG start --depins=aioz
```

**\***&#x50;lease note: Currently, official support is only available for AMD64. We will release open-source tools for key generation on all architectures in the future.

### Grass Configuration Guide <a href="#grass-configuration-guide" id="grass-configuration-guide"></a>

**For general users:**

**Simply click the "Connect to Grass" button in the client to set up and launch.**

**For command line users:**

**Step 1: Open Developer tools.**

1. **Using the menu:**

   * Click on the three vertical dots (menu) in the upper-right corner of your browser.
   * Navigate to **More tools**.
   * Click on **Developer tools**.

   **OR**

   * **Keyboard Shortcut:**
   * Press `Ctrl+Shift+I` (Windows/Linux) or `Cmd+Option+I` (Mac) to open Developer Tools directly.

**Step 2: Navigate to the Application tab.**

1. In the Developer Tools pane, click on the **Application** tab.
   * If you don't see the **Application** tab, you might need to expand the pane or click on the double arrow (>>) to see more tabs.

**Step 3: Locate LocalStorage.**

1. In the left-hand sidebar, under the **Storage** section, find and click on **Local Storage**.
   * You will see a list of domains.
2. Click on the domain <https://app.getgrass.io/>.

**Step 4: View LocalStorage data.**

1. In the right-hand pane, find the key named **userId**.

**Step 5: Copy the value of userId.**

1. Double-click on the value field of **userId** to select it.
2. Press `Ctrl+C` (Windows/Linux) or `Cmd+C` (Mac) to copy the value (make sure not to include the double quotes).

**Step 6: Configure the key you obtained using the following command.**

```
./PINGPONG config set --grass.access=*** --grass.refresh=***
./PINGPONG stop --depins=grass
./PINGPONG start --depins=grass
```

### BlockMesh Configuration Guide <a href="#blockmesh-configuration-guide" id="blockmesh-configuration-guide"></a>

**For general users:**

**Step 1: Enter your email and password.**

1. For new users of BlockMesh

Provide a valid email address and create a password of at least 8 characters, including special characters, to register for a BlockMesh account.

> \*Please ensure the email is yours and valid, or you won't be able to receive earnings.
>
> \*Save your password securely for future claim.

1. For registered users of BlockMesh

Enter the account and password you registered with [BlockMesh ](http://www.blockmesh.xyz/)to start.

**For command line users:**

Configure the email and password using the following command.

```
./PINGPONG config set --blockmesh.email=*** --blockmesh.pwd=***
./PINGPONG stop --depins=blockmesh
./PINGPONG start --depins=blockmesh
```

### DAWN Configuration Guide <a href="#dawn-configuration-guide" id="dawn-configuration-guide"></a>

**For general users:**

1. For new users of DAWN

**Step 1:** Click on '[sign up here](https://web.archive.org/web/20240908141213/https://chromewebstore.google.com/detail/dawn-validator-chrome-ext/fpdkjdnhkakefebpekbdhillbhonfjjp?authuser=0\&hl=en)' in the 'Setup guide' section.

**Step 2**: Enter your name, and a valid email address, and create a password with at least 8 characters.

> Remember to verify your account through the confirmation email sent to your registered email address.

**Step 3:** Enter your email and password.![](https://web.archive.org/web/20240908141213im_/https://docs.pingpong.build/~gitbook/image?url=https%3A%2F%2F4218866956-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FL3pmMG28FGN0WFBuuVhL%252Fuploads%252F6vbgVANgarxQTMZnuh3n%252Fimage_2024-08-16_17-58-41.png%3Falt%3Dmedia%26token%3D8b638986-792f-4df1-ada3-21a64501504c\&width=768\&dpr=4\&quality=100\&sign=274f2e8c\&sv=1)

> \*Please ensure the email is yours and valid, or you won't be able to receive earnings.
>
> \*Save your password securely for future claim.

1. For registered users of DAWN

Enter the account and password you registered with[ ](https://web.archive.org/web/20240908141213/https://blockmesh.xyz/)[DAWN](https://web.archive.org/web/20240908141213/https://chromewebstore.google.com/detail/dawn-validator-chrome-ext/fpdkjdnhkakefebpekbdhillbhonfjjp?authuser=0\&hl=en) to start.

**For command line users:**

Configure the email and password using the following command.

```
./PINGPONG config set --dawn.email=***  --dawn.pwd=***
./PINGPONG stop --depins=dawn
./PINGPONG start --depins=dawn
```

> Please remember to register for a new DAWN account first, as you cannot register through the command line interface.

### Hemi Configuration Guide

**For general users:**

**Step 1**: Click the f**aucet icon** to copy your address to your clickboard. You will be prompted to join the Hemi Discord server.

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2FAgdusqVQGBy0xnoLdChr%2FGroup%201.png?alt=media&#x26;token=c9cddfbe-eeb9-4963-a395-e9fd0b700d74" alt=""><figcaption></figcaption></figure>

**Step 2:** In the **#verify** channel, click the **Verify** button to unlock all channels.

**Step 3:** Click on **`Hemi Network`** in the top-left corner of Hemi Discord server. From the dropdown, select **`Linked Roles`**.

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2FwXjBWwP7KnUSAGjUMvuP%2FHemi%E7%AC%AC%E4%B8%89%E6%AD%A5.png?alt=media&#x26;token=2380bd3d-bdfc-49b9-be7d-f65363085228" alt=""><figcaption></figcaption></figure>

**Step 4:**&#x20;

1. In the modal, click **`Faucet access`**.
2. Connect Your **X** Account (formerly known as Twitter). Ensure your *X account is at least 14 days old.*

**Step 5:** Go to the **#💧|faucet-commands** channel. Type `/` and select `/tbtc-faucet`. Use **Command + V** (Mac) or **Ctrl + V** (Windows) to paste your copied address.

**Step 6:** Send the message, and you're all set to run the Hemi network!

**For command line users:**

**Step 1:** Run the following command to get your address.

```
./PINGPONG extra --depins=hemi
```

Example output:

```
INFO  btc_addr=mvDsquMZA57b*********uaFHCwAcJH7i
```

**Step 2:** Join the [**Hemi Discord server**](https://discord.com/invite/hemixyz)**.**

**Step 3:** In the **#verify** channel, click the **Verify** button to unlock all channels.

**Step 4:** Click on **`Hemi Network`** in the top-left corner of Hemi Discord server. From the dropdown, select **`Linked Roles`**.

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2FwXjBWwP7KnUSAGjUMvuP%2FHemi%E7%AC%AC%E4%B8%89%E6%AD%A5.png?alt=media&#x26;token=2380bd3d-bdfc-49b9-be7d-f65363085228" alt=""><figcaption></figcaption></figure>

**Step 5:**&#x20;

1. In the modal, click **`Faucet access`**.
2. Connect Your **X** Account (formerly known as Twitter). Ensure your *X account is at least 14 days old.*

**Step 6:** Go to the **#💧|faucet-commands** channel. Type `/` and select `/tbtc-faucet`. Use **Command + V** (Mac) or **Ctrl + V** (Windows) to paste your copied address.

**Step 7:** Send the message and you're all set to run the Hemi network!
