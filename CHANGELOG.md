---
Type: Doc
Use: Readme docs for Tokyo Terminal theme, VS Codium/Code version.
Tags: ["#documentation","#theme"]
Creation: 2026-01-15
Update: 2026-12-03
Contributors: [神縁]
Version: !!str 1.3.3
---

# Changelog
================================================================================

- **2026-01-26 T 01:40 + 02:00**:<br>
Initial commit of a usable version, there are definitely variables unset and forced to ff3b3b or FF0000 by default (I switch things to 00FF00 or 0000FF when I want to check the effect of the variable) Actual production red is decided to be ef2929 (Or 8B3A3A for an aged red).
- **2026-03-10 T 19:59 + 02:00**:<br>
Set up the colors for markdown format as it is the most used format for my text files. It matches almost exactly my obsidian theme, the obsidian theme has not been updated. I am not quite satified with italic color yet but haven't found the real trick. Maybe switch it to a bright yellow or make up a new pastel yellow.
- **2026-05-27 T 14:42 + 02:00**:<br>
Updated my languages to the usual Tokyo Terminal coding scheme. I mostly use Python and C/C++ these days so only focus on editing that.
- **2026-05-28 T 19:10 + 02:00**:<br>
Update KateX color scheme so that it matches the usual coding colors. I found I had to keep numbers in green for better visual appearance, the one that is usually used for comments. But cyan was not contrasting the KaTeX sections from the plain text. So it is... I also made the back returns and linebreaks signs barely noticeable.
- **2026-06-01 T 00:24 + 02:00**:<br>
First prod and publication ongoing. Updated all documentation files.
- **2026-06-02 T 20:07 + 02:00**:<br>
Only just noticed the cpp tokens are not all up-to-date. I will mostly copy the c tokens as I dig a bit deeper into this issue. I also revised shell and yaml for generic visual appearance as well as specific outlining in block of texts.
- **2026-06-04 T 01:48 + 02:00**:<br>
Experimenting with my old VBA .cls files. Using serkonda7 VBA syntax highlight extension that offers token for VBA and VB6 that are enough to emulate the old IDE look.
- **2026-06-07 T 18:08 + 02:00**:<br>
I had to edit an HTML file and took the opportunity to adapt the colour scheme to its language. Plus a lot of minor tweaks here and there.
- **2026-06-07 T 18:08 + 02:00**:<br>
One of my .tex documents needed editing so a few tokens got inserted at the bottom. The limit is passed now I have too many tokens for VS Codium to display hex colours properly everywhere. They are all working fine though and the scheme is nicely defined now.
- **2026-06-08 T 11:30 + 02:00**:<br>
Reworked yaml & json slightly for better coherence. Minor tweaks here and there.
- **2026-06-08 T 11:30 + 02:00**:<br>
Reworked CSS tokens as I was already pulled in the task. Not sure about the color of `entity.name.tag.css`, the orange colored keywords are not alwasy easy to decide. That will do for now.
- **2026-06-09 T 14:33 + 02:00**:<br>
source.json = bold was a case of bad copy paste as it was supposed to only impact curly bracket for a test. Now corrected and properly applied on curly brackets. Also updated the color of entity name tags in css as I could not stand the bold orange overflow when working on compressed css files. Finally I added basic js colour scheme as I had to go through a lot of these js files and it was painful to watch.
- **2026-06-12 T 17:47 + 02:00**:<br>
Reworked Python a little bit. Shell is also verified, a lot is covered in both languages. I finally went through Java common tokens and updated it to the Tokyo Terminal main theme. A lot of variables may be left in all languages but this should be already prod ready all around.
- **2026-06-14 T 23:19 + 02:00**:<br>
Took the time to verify most important languages. A few are left to blind luck but it should be all around pretty consistent and offer visual clarity. I have a nasty default text to fuschia in unknown languages and file formats, I have to manually precise that by default the standard is cyan.
- **2026-06-18 T 10:47 + 02:00**:<br>
Some color changes and quick fixes.
- **2026-06-18 T 11:11 + 02:00**:<br>
Found a small loop hole of missing tokens in c. preprocessor keywords
- **2026-06-21 T 12:34 + 02:00**:<br>
Found missing tokens in python as I am developping extensively in this language these days. Support type and null values are now properly rendered in their logical colors. `punctuation.terminator.rule.css` and separators in json are now white rather than #2a2436 for I could not see when I was missing them... I treat these as specific type of separators rather than newline characters. The separators are left #2a2436 in code. I might make all newlines characters grey #999998 or some other colour at some point - I have not found which one visually works but the current - and only leave #2a2436 for null & void values.<br>
I applied colouring to specific basic html tags that make the visual more defined now. There is an excess of pink <div> but that's ok, I cannot change the color of closing tags without losing some visual cue of enclosement.<br>
Passing the changes as pre-PROD 1.2.7, PROD is 1.3.0 when all languages are covered at least partially. Here is missing basic support for : java, solidity, typescript, go and probably others. It's getting better though, mostly need to be careful with the default text to #ff418e, I am not even sure what triggers it and if I needed that variable so for good reasons or not.
- **2026-06-23 T 23:34 + 02:00**:<br>
Reworked the HTML tags by adding i, resolving strong to bold red and removing the text.html.derivative scopes so that they apply to markdown.
- **2026-07-01 T 20:10 + 02:00**:<br>
Added Go Language tokens. Maybe I should give a different colour to interface as it is a very specific type. Either in pink or purple. Not yet sure. Added Solidity Language but the Visibility Extension by juanfranblanco, although recommended has negative votes attached mentionning malwares. I have no Time to investigate further yet. Also change decorators to appear purple and bold and some dark cyan type modifier to appear non-bold for visual separation.
- **2026-07-01 T 21:16 + 02:00**:<br>
Noticed VBA Options were not bold and not all covered just after publishing. Set for 1.2.9 once php is covered too.
- **2026-07-01 T 23:45 + 02:00**:<br>
Finished to update PHP and added SQL. Adress punctuation changed to link blue #3465a4 need to be enforced in other languages including c/cpp.
- **2026-07-10 T 15:21 + 02:00**:<br>
Minor tweaks. I am thinking about developping a cfg keywords extensions as the game cfg I am working on at the moment tend to have all keywords reverting to source.ini token. seta, bind, alias in pink is kind of ugly and disorienting for a visual approach like Tokyo Terminal.
- **2026-07-30 T 23:56 + 02:00**:<br>
Added C# tokens. It should cover a relatively large scope. Tweaking more would need to actually code in cs.
- **2026-08-28 T 18:00 + 02:00**:<br>
Added .lua scripts tokens. Not sure if `local` keyword should be cyan like a type or purple like a decorator. Also, decorators should probably be italic and purple rather than bold.
- **2026-09-10 T 14:28 + 02:00**:<br>
Reworked the basic **Rust** tokens a bit. Full Support for **Rust** lang from now on.
- **2026-12-03 T 12:34 + 02:00**:<br>
I noticed python had built-in comment reminders, they are only few but \[NOTE,FIXME,BUG,TODO,XXX,HACK\] all work natively (Missing \[REVIEW,!!!,???\]). Old red is now used for these while it made more sense to use blue links for the import section. Minor tweaks along. I decided to leave `constant.character.escape.markdown` in #999998 but solid candidates are `#116d61` and `#ffe61c`. `meta.tag.structure.p.start.html entity.name.tag.html` kept at #999998 as being a specific punctuation tag although I hesitated for a second to bring it back to pink. `string.unquoted.plain.in.yaml` is now in bright blue #3465a4 rather than being treated as a link, it was first thought to be the Obsidian links in square brackets color but now I am not sure what this is in yaml so I put a pretty sentinel value.