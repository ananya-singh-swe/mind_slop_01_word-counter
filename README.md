# Mind slop
Software written by a brain that occasionally gets used.

I am implementing simple projects using my OWN brain. Yea, on rare occasions I tend to do that. Interestingly I find it fun this time.
I discovered I was stuck in a very funny place. I figured I had two options:
- Option 1: do simple projects that are beneath me and not good enough for a project portfolio in this era of AI where impressive projects and startup are apparantly being built in a weekend. 
OR
- Option 2: pickup something impressive and godly complex, keep rage-prompting AI (best-technique in my opinion) and then do your best to understand what AI did for you, followed by failing to explain what the hell is going on.

Then I figured I had a third option: become completely unserious and waste my and your time. I love that. Because let's be honest everything is completely unserious and made up.

So obvious conclusion, I will do simple projects, and I love journalling and being expressive and overthinking so I will record all of that in README.md files. Idk what those README.md files are for, so journalling whatever I want it is.

## What am I actually building here?
Well, a word counter ofc. How else will I check if I am overexplaining... AGAIN??
So I want the program to be able to:
- Take a file as input
- Count number of words in the file, now what consitutes a word? Surrounded by whitespaces: space/newlines/tabs,  or punctuation marks, starting word of a file will only have that after word ends.
Output total word count.
- As always handle invalid input like uninvited comments of your aunt who claims to be just looking out for you like she would for her own child. So handle invalid aunts... i mean files.
 
## Being problematic :)
Role-playing the problematic client who finds problems for every solution, because I love being a problem, for once nothing to fix from my side, am I right?
"Ananya, you mentioned punctuation marks,  what happens with Don't, well-known, 3.14, how many words is each of those?"
I don't know ughh. Don't looks like 1 word but is 2- do not. well known has to be 2 come on, are numbers words? I would count it as 1 but the computer is stupid. So what are the rules really? I remember shell cmd wc, I will look at it's rules in terminal for guidance.

## "man" of the hour: wc
So it chose the simple route: word is sequence of chars demilited by whitespace or beginning of input or end of the input. 
I want a more complicated, a better wc than the one designed in shell to satisfy my godly ego but let me first implement the basic wc. Don't worry ego satisfaction will always stay a priority in my life, no humbleness in sight over here.

## The Application: Word Counter
### Version 1 — Basic word counter
- Match the behaviour of wc -w.
- Handle file input and errors.
- Test against the actual Linux command.
