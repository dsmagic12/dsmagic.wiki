The recommended way to implement the code is by adding it to your site's master page. This will allow the code to load on each page of your site, enabling you to easily take advantage of the configuration user interface.

<ol>
<li>Download a copy of oslo.master from your top-level site's master page gallery; open it in a text editor</li>
<li>Jump to the end of the find and you should see something like this:<quote>	&lt;SharePoint:ScriptBlock runat=&quot;server&quot;&gt;
		var g_Workspace = &quot;s4-workspace&quot;;
	&lt;/SharePoint:ScriptBlock&gt;
&lt;/body&gt;
&lt;/SharePoint:SPHtmlTag&gt;
</quote></li>
<li>Insert the following code just before the &lt;/body&gt; tag
    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
    <script type="text/javascript" defer="defer">
    	var siteRoot = '//'+ window.location.host + _spPageContextInfo.webServerRelativeUrl;
    	var to1 = setTimeout(function(){
    		var headTag = document.getElementsByTagName('head')[0];
    		var scriptTag = document.createElement('script');
    			scriptTag.type = 'text/javascript';
    			scriptTag.defer = 'defer';
    			scriptTag.async = 'async';
    			scriptTag.src = siteRoot +'Style Library/DS_Namespace-1.js';
    			headTag.appendChild(scriptTag);
    		var to2 = setTimeout(function(){
    			var bodyTag = document.getElementsByTagName('body')[0];
    			var linkTag = document.createElement('link');
    				linkTag.type = 'text/css';
    				linkTag.rel = 'stylesheet';
    				linkTag.href = siteRoot +'Style Library/DS_styles.css';
    			bodyTag.appendChild(linkTag);
    			var linkTag = document.createElement('link');
    				linkTag.type = 'text/css';
    				linkTag.rel = 'stylesheet';
    				linkTag.href = siteRoot +'Style Library/styles/rtePageStyles.css';
    			bodyTag.appendChild(linkTag);
    		}, 35);
    	}, 25);
    </script>
    <!--[if IE]>
    <script type="text/javascript" defer="defer">
    		setTimeout(function(){
    			var bodyTag2 = document.getElementsByTagName('body')[0];
    			var linkTag2 = document.createElement('link');
    				linkTag2.type = 'text/css';
    				linkTag2.rel = 'stylesheet';
    				linkTag2.href = siteRoot +'/Style Library/DS_oldIE_styles.css';
    			bodyTag2.appendChild(linkTag2);
    		}, 200);
    </script>
    <![endif]-->
</li>