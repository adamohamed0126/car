function main() {
    const numbers = [];
    
    function promptUser() {
        readline.question('Enter an integer or "q" to quit: ', (input) => {
            if (input.toLowerCase() === 'q') {
                console.log('\nNumbers entered:', numbers.join(', '));
                console.log(checkProductCondition(numbers));
                readline.close();
                return;
            }
            
            if (!isValidInput(input)) {
                console.log('Error: Please enter a valid integer or "q" to quit.');
                promptUser();
                return;
            }
            
            const num = parseInt(input);
            numbers.push(num);
            promptUser();
        });
    }
    
    console.log('Welcome to the Integer Product Checker!');
    console.log('Enter integers one by one, then enter "q" to quit and see the result.');
    promptUser();
}

function checkProductCondition(numbers) {
    if (numbers.length < 3) {
        return "Condition was not met (less than 3 numbers entered)";
    }

    for (let i = 0; i < numbers.length; i++) {
        for (let j = i + 1; j < numbers.length; j++) {
            const product = numbers[i] * numbers[j];
            if (numbers.includes(product) && numbers.indexOf(product) !== i && numbers.indexOf(product) !== j) {
                return `Condition is met: ${numbers[i]} x ${numbers[j]} = ${product}`;
            }
        }
    }
    
    return "Condition was not met";
}

const readline = require('readline').createInterface({
    input: process.stdin,
    output: process.stdout
});

function isValidInput(input) {
    if (input.toLowerCase() === 'q') return true;
    const num = Number(input);
    return !isNaN(num) && Number.isInteger(num);
}

// Start the program
main();
