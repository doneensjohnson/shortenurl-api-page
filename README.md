#Reflection - Shortened URL using Bitly API Challenge

# [Original Github for Commits] (https://github.com/doneensjohnson/url-shortening-api-landing-page)
# [Final Site] (https://shortenurl-api-page.vercel.app/)
# [Presentation] (https://docs.google.com/presentation/d/1eagVD2pjdLAyCW2OKC6TLJg-pkSsKHEGp5iA_keESmU/present?slide=id.gc6f80d1ff_0_0)

I decided to work with the URL Shortening API challenge, because no one else selected it. Somebody had to represent it! Although the landing page seemed to have many design pieces to create, I did not run from it because I needed the practice with design. This challenge allowed me to see how far I've come with designing a page. I only had two visible issues with positioning the backgrounds and information cards, but they were not major enough to cry over. 

My development process consisted of determining how many sections to break up the challenge. I decided to work in this order:
Day 1 was design:
(1) Organize the HTML containers
(2) Add bootstrap
(3) Add the empty-input validation and error messages
(4) Add the Media Query
(5) Add the ARIA labels 

Day 2 was functionality:
(6) Display the shortened URLs
(7) Added local storage
(8) Add the copy-to-clipboard functionality

Once all the coding was done, I focused on deployment to Vercel. I had to use Vercel due to the Bitly access ticket needing to remain secure. Therefore, I used the environment variable in Vercel, rather than hosting on Github's public domain. I faced multiple challenges in getting the page to deploy in Vercel. I kept receiving a 404-Page Not Found and 404-Page Not Deployed message. I spent hours trying to correct it. I finally decided to create a new Github and new Vercel project. After connecting them, I had deployment success and received a blank white page. I then decided to manually upload the necessary files to the new repo and instantly saw the landing page appear. One of the issues I noticed was my index.html page being nestled in the wrong folder, so Vercel was looking for files in the wrong area. If I were to complete this task again, I would start with deployment and then push files with basic text and background to be sure that works, rather than waiting until the end to deploy and have to fix so many time-consuming errors. At the end, it was a success and the page works!
