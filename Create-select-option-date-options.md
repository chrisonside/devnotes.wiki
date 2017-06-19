	(function() {
		const formInit = new Form('#form', '.field');
		formInit.formSetUp();
		// Create form select options
		createDocFragOptions('day', 0, 31, false);
		createDocFragOptions('year', 1937, 2017, true);
	}());

	function createDocFragOptions(target, rangeLower, rangeUpper, reverseOrder) {
		var target = document.getElementById(target);
		let df = document.createDocumentFragment();
    	// Check if I need to convert them to numbers
    	let i = rangeLower;
    	for (i; i <= rangeUpper; i++) {
        	const option = document.createElement('option');
        	option.value = i;
        	option.appendChild(document.createTextNode(i));
        	if(reverseOrder) {
        		df.insertBefore(option, df.childNodes[0]);
        	} else {
        		df.appendChild(option);
        	}
    	}
    	target.appendChild(df);
	}