The following is the minimum steps needed to install BRAGbook on Wordpress.
Additional configuration options will be detailed later in the guide.

1. Download the zip file for the current BRAGbook plugin from the following location:
https://github.com/bragbook/BRAGbook/releases/latest
2. Within your Wordpress dashboard go to:Plugins > Add New > Upload Plugin
3. From here you can upload the zip file downloaded in step one. Be sure to click the link to activate the plugin after it has installed.
4. A new menu item will appear on the Wordpress Dashboard side menu called “BRAGbook”. Go to the option under this called “BRAGbook Settings”.
5. On the settings page there are three settings which must be set for BRAGbook to function properly: API Key, Client ID, and Gallery Page Name or Gallery Page ID Number 
    1. API Key: This is needed for the My Favorites function of the gallery to work properly. This API Key will have either been provided to you or can be obtained within the BRAGbook dashboard under the “Developer Gallery Integration Tools” of the B & A Gallery section.
    2. Client ID: This is a unique identifier assigned to the client. In most cases it is the last name of the client. This will have been provided to you or can be obtained within the BRAGbook Dashboard in the same place as the API Key.
    3. Gallery Page Name or Gallery Page ID Number: Which of these two fields you use depends on if you have permalinks activated or not. If you are using permalinks you will want to enter the name of the page that you plan to place the gallery on into the option for “Gallery Page Name”. This will often be something like “gallery” or before-after-gallery”. If you are not using permalinks you will need to enter the page id of the page you want to install the gallery on into the “Gallery Page ID Number” option. Note that if you are not using permalink you will also want to uncheck the “Pretty URLS” Option.
6. The final step to installing the BRAGbook gallery is to create a Wordpress page that matches the name defined in the last step and put the following short code on it:
[bragbook_shortcode]
7. Publish the page and you should be all set. 