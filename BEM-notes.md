#BEM notes

When deciding what the block is, it's the element that really matters in that part of the page - e.g. the article. 

Things can be elements (__) even if they are not direct children of the block. So in this example, even though blocky__title sits within blocky__inner, it is still an element of the block (blocky).  

	<div class="blocky">
    	<div class="blocky__inner">
      		<h1 class="blocky__title">Hi</h1>
    	</div>
    </div>

If you have a modifier, you must always have the element as well. So: 

	<p class="blocky__copy blocky__copy--ishighlighted" 

<https://twitter.com/eduardoboucas/status/591332733944598528>

<http://codepen.io/eduardoboucas/pen/LVYoqO>