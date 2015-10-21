#Adding cache busters

Most common example is replacing timestamps with randomly generated numbers

An example of using the javaScript Math object on a standard tag used for impression tracking only: 

	<script language="JavaScript">
            ord=Math.random()*10000000000000000000;
            document.write('<img src="//ad.doubleclick.net/ddm/ad/exampletracker.1234;sz=1x1;ord='+ord+'?" alt="Advertisment" WIDTH="1" HEIGHT="1" BORDER="0">');
        </script>
        <noscript>
            <img src="//ad.doubleclick.net/ddm/ad/exampletracker.1234;sz=1x1;ord=[timestamp]?" WIDTH="1" HEIGHT="1" BORDER="0" alt="Advertisment">
        </noscript> 
        

###Useful pages: 
<http://www.adopsinsider.com/ad-ops-basics/what-is-a-cache-buster-and-how-does-it-work/>
<https://support.google.com/dfa/partner/answer/134572?hl=en>