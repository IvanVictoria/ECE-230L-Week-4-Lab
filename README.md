# Lab 04 - SOP/POS and KMaps

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

	In this lab we learned how to use K-maps to make digital logic expressions from a truth table.
	We used both Sum of Products (SOP) and Product of Sums (POS) implementations.
	We then simulated these expressions in Verilog and loaded them into the Basys3 board and verified that they are equivalent.

## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?
	KMap Values are able to go over edges because adjacent cells only differ by 1, including cells on opposite sides.
	
### Why are the names Sum of Products and Products of Sums?
	In SOP, 1’s are grouped together, making the variables connected by ANDS and then connecting the minterms by ORS.
	POS are the opposite, grouping 0’s connected by ORs and then connecting the maxterms with ANDS.

### Open the test.v file – how are we able to check that the signals match using XOR?
	We can use an XOR to check that our signals match because if the signals are the same, the XOR outputs a 0.
	If they are not the same, the if statement detects that and outputs an error log.
	Doing this by comparing both the minterm and maxterm to our naive solution ensures that they are equivalent.
