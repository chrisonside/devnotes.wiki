So I wanted to create 3 arrays: 

* An array of articles in the 'how' category. 
* An array of articles in the 'what' category. 
* An array of articles in the 'new' category. 

I wanted to create an abstract function that would: 

* allow me to set the values for each individual array entry (i.e. the values for each article) in the actions.class
* I could then easily call those values in the view (without resorting to logic in the view)

So I'll eventually be passing through to the view, an array of cleanArticles ('clean' as the array entries (articles) will already be populated with the relevant values (as opposed to just returning the whole articles and expecting the view to do the logic work): 

	$this->howArticles = $this->setArticleData('how');

	$this->whatArticles = $this->setArticleData('what');

	$this->newArticles = $this->setArticleData('new');      


The function we call (setArticleData) creates an initial ('unclean') array of articles for each category (e.g. the 'how' category). It then loops through this unclean array, and for each unclean array entry, we create a new entry in the newly created $cleanArticles array - each of these new entries will be an array itself, populated with key => value entries). Finally we return that $cleanArticles array. 

	function setArticleData($category) {
	
		// Set the category using the passed-in string. 
		$cat = $this->getCategory('tissot-article-' . $category, $format = 'code');

       // Grab the articles under that category 
       $articles = $this->getArticles($cat);

	$cleanArticles = array();

	foreach($articles as $article){
		$cleanArticles[] = array(
			'headline' => $article->getHeadline(),
			'teaser' => $article->getTeaser(),
			'content' => $article->getContent(),
			'image' => $article->retrieveFirstImage()
		);

	} 
    return $cleanArticles;
  	}
        
        
So I declare that I'm creating an array of articles - I called it cleanArticles as the returned array of articles will be populated with the relevant values (as opposed to just returning the whole articles and expecting the view to do the logic work). N.b. when writing the function, the next line I actually wrote was the bottom line (return $cleanArticles;) - this was logically the next line to write - I'm declaring that I'm creating an array, so it's very likely that I'll want to return that array afterwards). 

I then looped through this 'unclean' array (so through each of the articles in this category), and for each article, I created a new entry in the $cleanArticles array (the array I'll actually be returning - so the entries will be $cleanArticles[0], $cleanArticles[1]). When I say in the function $cleanArticles[] = array(…, I don't put a number in the [], as this number will increment automatically each time the foreach loop (foreach($articles as $article…) loops through.

An array of clean articles gets returned from this function, whereby the logic work has been done and where keys and values have been set for each article (I can then simply quote the keys in the view). 

Now in the view, I can for example loop through articles for each section, and simply echo each article's 'headline' value (so no real logic is being done in the view): 

	<?php foreach ($howArticles as $key => $article): ?>
    	<?php echo $article['headline'] ;?>
	<?php endforeach ?>

#####Looking at this in more detail

This is what gets returned from the function setArticleData($category):

	array (size=2)
  		0 => 

    		array (size=4)
   
      			'headline' => string 'HOW - article two header' (length=24)

      			'teaser' => string 'HOW - article two teaser' (length=24)

      			'content' => string 'HOW - article two body copy' (length=53)

      			'image' => object(IDA_Media_AttachedMediaDataObject)[125]
         		// Followed by all sorts of other image object properties 

  		1 => 

    		array (size=4)

      			'headline' => string 'HOW - article one header' (length=24)

      			'teaser' => string 'HOW - article one teaser' (length=24)

      			'content' => string 'HOW - article one body copy' (length=53)

      			'image' => object(IDA_Media_AttachedMediaDataObject)[105]
        		// Followed by all sorts of other image object properties

### If I wanted to set the index of each element in the array to be a specific value (other than an incrementing number)… 
When I was populating the new array, rather than let the index value increment by itself, I'd set what I wanted it to be. I could then call that element by name rather than number, as per my example.  

	function setArticleData($articles){

            $cleanArticles = array();

            foreach($articles as $article){
                $cleanArticles[$article->getHeadline()] = array(
                    'name' => $article->getHeadline(),
                    'image' => $article->retrieveFirstImage(),
                    'url' => $article->getTeaser()
                );
            }

            var_dump($cleanArticles['Clinique Product Two Name']);
            return $cleanArticles;
        
        } 