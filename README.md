These web pages are experimental, not fit for serious utility.  The data they use and store is all in your local cache, 
so it's pretty safe, but it's not backed up anywhere, and good luck finding it if you want to do something else with it.

Both programs are reasonably accurate, easy to use, and reliable in my experience.  The calendar is based on some very old, 
well-worn algorithms courtesy of Karl Gauss and Julian Scaliger.  The interface is no threat to Google's.

Kalendar is a hand-edited revision of kalends-calendar, which was mostly Claude.  In addition to correcting U.S. observance of holidays that fall on weekends (which slide either forward, Sunday to Monday, or backward, Saturday to Friday), and adding a report of the ISO week numbers of the month shown, it compacts the navigation controls to better fit a phone, and expands the list of holidays.  Leap-year is calculated according to Gregorian standard, until the year 4000.  The solar year is a tiny smidge shorter than the rule accounts for, so kalendar leaves out leap-day every 4000th year.  I don't suppose anyone will care. 

Federal holiday observance is kinda fiddly:  anything that falls on a Sunday migrates to Monday, and Saturday holidays move to Friday.  Election day and Inauguration day have their own rules, although they aren't really holidays for most people.  I like having a reliable place to look for these, and major religious holidays, and the season changes, and the 'daylight-saving' time changes, which keep changing.  The lists are easy to update, but you do have to open the .html file.

These days, I mostly use kalendar for a diary.  It's very private, and my appointments are in my pocket instead of the cloud. 

If you want to run kalendar or med-tracker on a phone, you need Termux, and I can't get into that here, except to say you can get the correct version from Fdroid (sorry, iPhone users).  Any platform that can run 'python -m http.server 8080' (e.g.) can serve these up to your local browser.
