1) What is the output of the following code?
<code><pre>
for (var i = 1; i <= 5; i++) {
  setTimeout(function() {
  console.log(i + " ");
  }, i * 1000);
}
</pre></code>

http://plnkr.co/edit/gAhNc3who1xVz2iBQzVL

Ans: 6 6 6 6 6

Solution to get  5 different `i` values:
1) `IIFE`
2) using `let` keyword in `for` loop. (`let` keyword creates a brand new variable for every iteration).






