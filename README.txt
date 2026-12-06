SIA EVENTS WEBSITE — STATIC HTML PROJECT

Open index.html in a browser or deploy the folder to a static host.
The HTML contains all styling, scripts and service content. No build step is needed.

ADD YOUR REAL MEDIA
1. Put your photos and MP4 videos in the media/ folder.
2. Find the SITE object near the bottom of index.html.
3. Set heroVideo: 'media/sia-highlight.mp4' and heroPoster: 'media/hero-wedding.jpg'.
   The banner plays muted, loops and offers pause and sound controls; a still is used when no video is configured.
4. Set aboutPhotos: ['media/about-wedding.jpg','media/about-decor.jpg'].
5. Set servicePhotos: {weddings:'media/wedding.jpg',concerts:'media/concert.jpg',corporate:'media/corporate.jpg',expos:'media/expo.jpg',marketing:'media/marketing.jpg'}.
6. Replace portfolio: [] with actual media entries. Example:
   portfolio: [
     {title:'Your actual event title',category:'weddings',type:'photo',src:'media/event.jpg'},
     {title:'Your actual video title',category:'concerts',type:'video',src:'media/reel.mp4',poster:'media/reel-poster.jpg'}
   ]
   Categories: weddings, concerts, corporate, expos, marketing, decor.
7. Add only authentic, approved testimonials to testimonials: [{quote:'...',name:'...'}].
8. Replace the placeholder lotus wordmark if you have an official logo.

PRODUCTION SETUP
- The demo images are AI-generated illustrative crops from design references, not actual Sia Events projects. Replace them before public launch.
- The inquiry form currently opens a mailto draft; to receive submissions directly, configure a secure backend endpoint in SITE.inquiryEndpoint with validation, spam controls and appropriate privacy handling.
- Google Analytics is optional: set SITE.analyticsId to your real GA4 measurement ID after configuring privacy/consent as appropriate.
- Configure HTTPS/SSL and your domain on your host; add the final canonical URL, sitemap and social sharing image after deployment.
- This is a responsive one-page static website, with an editable content configuration, not a server-based CMS. Add a CMS, blog/project routes, and storage later if needed.
- Fonts are loaded from Google Fonts with local fallbacks. Optimize actual event photos and use compressed MP4/H.264 or compatible video.
