Rules:

1. Each line can have a maximum of 91 characters (45 maximum to the left + the spine letter + 45 maximum to the right. Of course, there should only be full words -- no character breaks in the middle of a word.

1. There are two types of mesostic: fifty percent and one hundred percent. In a fifty-percent mesostic, between any two spine letters, you can't have the second spine letter. In a one-hundred-percent mesostic, between any two spine letters, you can't have either spine letter. In the mesosticmatic we were looking at, it is programmed to be a 50% mesostic, though it could be cool to make a 50% or 100% option mesostic in our version, if it's easy and we have time.

1. The normal vs. spare vs. very sparse wing text option is the most interesting. Basically, not every possible "legal" word is added between spine letters. By legal, I mean one that abides to the 50% rule mentioned above. Each legal word is evaluated by a random calculation to determine whether or not to include it. Here is what Nicki, the writer of the Django mesostic, had to say about the method she used:

> When I find a "legal" wing word (that is one that abides the 50% mesostic rule), I use a random number generator to determine whether to actually include the word or not - it picks an int in the range 0 to n, where n is determined by which of normal, sparse, or very sparse the user chose, and if it picks 0 it includes the word. Normal is the base value, sparse = 2 * normal, and very sparse = 2 * sparse. I used 2, 4, and 8 in the original code and 8, 16, and 32 in the refactored version - it took a little fiddling to get results that felt about right. The implementation of this concept is somewhat arbitrary and could be implemented in a different way if you have a different idea.

4. If a mesostic cannot be generated using the source text and spine word(s) provided, an error message is printed out along with the incomplete mesostic. Assuming a single mesostic can be generated, if someone requests multiple mesostics be generated (the option of 1-99), mesostic 2 should begin in the source text where mesostic 1 left off, and can loop back to the beginning of the source text if necessary.

