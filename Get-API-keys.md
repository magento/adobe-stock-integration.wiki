## Retrieve the Adobe Stock API Key and Secret

In order to use Adobe APIs you need to have an [adobe.com](https://adobe.com) account.

1. Login to [console.adobe.io](https://console.adobe.io/)

2. Go to **Projects** tab ([console.adobe.io/projects](https://console.adobe.io/projects)) and create a new project

![image](https://user-images.githubusercontent.com/2028541/81056256-1ed07900-8ec2-11ea-8643-a1a7b904ebf2.png)

3. Add API to the created project

![image](https://user-images.githubusercontent.com/2028541/81056444-75d64e00-8ec2-11ea-9f14-af7058c58e48.png)

4. Select **"Creative Cloud" -> "Adobe Stock"** service.

![image](https://user-images.githubusercontent.com/2028541/95463239-73e05180-0970-11eb-84fb-cb2178dfd128.png)

5. Select **"Oauth 2.0 Web"** platform

 - Specify the **Redirect URI**: `https://<hostname>/<backend_frontname>/adobe_ims/oauth/callback/`
 - Specify the **Redirect URI pattern**: `https://<hostname>/<backend_frontname>/adobe_ims/oauth/callback/.*` escape any dots in the hostname with preceding `\\` (wildcard at the end to handle the Magento admin panel secret key)

6. Save the configured API

![image](https://user-images.githubusercontent.com/2028541/82827900-d9431280-9ea7-11ea-832c-4d31bab73f15.png)

7. Finally copy the **Client ID** and **Client Secret** keys from the created project

![image](https://user-images.githubusercontent.com/2028541/81057300-111bf300-8ec4-11ea-937e-20db5ad460f0.png)

8. Save the keys in the corresponding fields in Magento Stores Configuration: `Stores -> Configuration -> Advanced -> System -> Adobe Stock Integration`

![image](https://user-images.githubusercontent.com/2028541/70395311-485da500-19f5-11ea-9017-b89df7038571.png)