>When you put a pdf in a link tag it usually opens up in the browser. If the browser supports `download ` it avoids the extra step.
	
	<a href="https://wadeassets.timeincuk.net/wp/prod/uploads/sites/16/2017/04/Cetaphil_Consumer_Leaflet_CET17-02-0084FINAL-min.pdf" class="js-article__download-pdf" download>
		Download leaflet
	</a>

So if you use the download attribute, it'll download the leaflet on browsers that support it, but on IE11 and IOS Safari, rather than download automatically to your browser/mobile device, it just opens in the browser instead, which is fine.

Remember to compress the PDF (especially if larger than 1mb) before uploading to media section of WADE.