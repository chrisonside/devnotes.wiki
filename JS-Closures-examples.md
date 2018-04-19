	function outerFunction() {

		var privateVar = 1;
		var privateVar2 = 2;

		function innerFunction() {
			privateVar++;
			console.log(privateVar + privateVar2);
		}

		return innerFunction;
	}

	var counter1 = outerFunction();
	var counter2 = outerFunction();
	counter1(); // 4
	counter2(); // 4





	function countVehicles(noun) {

		var count = 0;
		// This log will only show up once for each time the outerfunction is called and a new private scope is returned (e.g. var cars = countVehicles('cars'))
		console.log(count);

		return function() {
			count += 1;
			return count + noun;
		}
	}

	var cars = countVehicles('cars'); // will display the console log of 0
	cars(); // 1 cars
	cars(); // 2 cars
	
	var bikes = countVehicles('bikes'); // will display the console log of 0
	bikes(); // 1 bikes
	bikes(); // 2 bikes