# On Linux

### **Step 1**: Log in to the [Multi-Mining App web interface](https://app.pingpong.build/mining/devices) and create a device.

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2FlPrYhiq2CMSf7VEtY1bn%2Fimage.png?alt=media&#x26;token=5d5bd326-06a6-4798-94fd-2e217b2568c5" alt=""><figcaption></figcaption></figure>

### **Step 2**: Copy the device key.

<figure><img src="https://144078259-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F2dJS4wFAJTaajTHL2zNf%2Fuploads%2F0EJExLK8A6x4T2iLZBrD%2Fimage.png?alt=media&#x26;token=974ab430-fdd7-4512-a2ae-90eaa79cd312" alt=""><figcaption></figcaption></figure>

### **Step 3**: Download the latest version of the Multi-Mining App on your Linux system using the command line:

<pre class="language-bash"><code class="lang-bash"><strong>wget https://pingpong-build.s3.ap-southeast-1.amazonaws.com/linux/latest/PINGPONG
</strong>
chmod +x PINGPONG
</code></pre>

### **Step 4**: Configure the device key and start running the app:

```css
./PINGPONG --key=***
```

* For network configuration details, please refer to the configuration guide:

{% content-ref url="configuration-guide" %}
[configuration-guide](https://docs.pingpong.build/multi-mining-app/run-pingpong-app/configuration-guide)
{% endcontent-ref %}
