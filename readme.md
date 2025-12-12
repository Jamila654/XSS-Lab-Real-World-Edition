Reflected XSS Lab – Real World Edition

Live URL: https://your-vercel-url.vercel.app (replace with your actual link)
Challenge Info

Difficulty: Easy (true beginner)
Category: Web Exploitation – XSS


Description
A simple website with a search feature that echoes back whatever you type.
There is a secret flag hidden on the site that normal users can’t reach directly.
Your goal: exploit the reflected XSS vulnerability using a 2025-style payload and make the browser load the hidden flag page.
What You’ll Learn


Always check page source – developers leave comments
How real reflected XSS is delivered via URLs

How to Start

Open the site
Go to the Search page
Find the XSS bug
View page source for a tiny hint
Deliver the final payload and enjoy the flag!

Flag Format
textSTRIX{...}
Good luck and happy hacking!
(If you get stuck for more than 20 minutes, remember: real hackers read the source.)