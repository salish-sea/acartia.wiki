Welcome to the [Acartia.io](https://acartia.io/) data cooperative wiki!

Acartia is a decentralized data cooperative designed to share community science observations of marine animal locations, including in real time. Its goals are to catalyze (killer) whale conservation first and ecosystem monitoring second. We welcome your help designing and developing this open source code that demonstrates the ecological, scientific, and societal advantages of web3 technologies.

# Recent progress 
Quarterly steps forward... relative to our phased development plan in the [Acartia README](https://github.com/salish-sea/acartia/blob/main/README.md):

* Next: Continuous Integration within acartia repo (fork of TypeHuman/SSEMMI); Acartia data scheme revisions and database clean-up; syncing updates made in Cascadia web app with extant Acartia records; curation of records, including merging duplicates & deletion; derivation of a more granular trust model.
* Spring 2025: initiation of new Swinburne student team project (3 sprints by November)... and UC Irvine UX team (Eurie, Elise, Matea)
* Winter 2025: integration with iNaturalist community data via the salishsea.io prototype (lead dev = Peter Abrahamsen)
* Fall 2024: v2 UI from Swinburne and UX/design teams (presented in November) deployed in a new staging environment.
* Summer 2024: Major front end improvements in progress by Swinburne dev team (Robert, Tom, Hayden, Daniel, Yeojin, & Tharin) guided by UX/design team (Eurie, Qianyu, Dhruv)
* Spring 2024: Increased collaboration with UX/design team (Megan, Jill); proposal & initiation of 6-student project via Swinburne University.
* Winter 2023: Testing of existing integrations (WRAS, ERMA, orca-salmon dashboard, Whale Alert notifications); export and sharing of high-light "tracks" for key species (SRKW transits of Puget Sound, Bigg's, humpback, and grays); UX/design team forms and reports on initial heuristic study.
* Fall 2023: Data filtering via [WhaleAware](https://whaleaware.org/) via a [Salish Sea view in the map UI](https://geo.pointblue.org/whale-map/index.php?nms=sal); Orca Network funded by [Quiet Sound project](https://quietsound.org/active-projects) to provide real time sightings to WRAS via Acartia.io for second phase; attribution by WRAS for end-users and web site visitors. 
* Summer 2023: Integration with the Whale Report Alert System (WRAS)
* Spring 2023: Customization of [Whale Alert mobile app](https://www.whalealert.org/) for prevention of strike by recreational boaters within the Salish Sea, and reduction of underwater noise pollution from boats near whales (funded by the Northwest Fund for the Environment)
* Winter 2023: Integration of real time data with the [ERMA Northwest](https://erma.noaa.gov/northwest) oil spill response web app; API documentation.
* Fall 2022: Orca Network funded by [Quiet Sound project](https://quietsound.org/active-projects) to provide real time sightings to WRAS via Acartia.io for 6-month test; [Orcasound integration with Acartia](https://github.com/orcasound/aifororcas-livesystem/issues/111) begins during Microsoft Hackathon with mapping acoustic detections and moderation into the Acartia data scheme.
* Summer 2022: Orca Network and Beam Reach beta-test Cascadia web app and Whale/Ocean Alert mobile apps as input devices
* Spring 2022: [Community Science & the Acartia data cooperative: session at the 2022 Salish Sea Ecosystem Conference](https://youtu.be/7JkY_O7f_O8?t=10) (YouTube video) Chaired by Dr. Val Veirs of [Beam Reach](https://beamreach.blue) and Professor Emeritus of Physics and Environmental Science at Colorado College.

## Video overview: 2022 Salish Sea Ecosystem Conference

<a href="http://www.youtube.com/watch?feature=player_embedded&v=7JkY_O7f_O8&t=10" target="_blank">
 <img src="http://img.youtube.com/vi/7JkY_O7f_O8/mqdefault.jpg" alt="Watch the video" width="240" height="180" border="10" />
</a>

TABLE OF CONTENTS
Start times for each speaker and section of the panel discussion

[00:00:14](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=14s) Intro by Val Veirs

[00:02:33](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=153s) Panelist introductions

[00:05:22](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=322s) Susan Berta, Orca Network / Langley Whale Center -- “Orca Network’s Whale Sighting Network: benefits of a real-time sighting network empowering community science”

[00:23:39](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=1419s) Scott Veirs, [orcasound.net](https://www.youtube.com/redirect?event=comments&redir_token=QUFFLUhqbjhwSlMyNkNlT0VIal9mRGFlX0RDN1ZOTWJHd3xBQ3Jtc0tsVGN0SVNXcjNBVS1XdW9pZjNfX0tLQnUwdjRjLTY3WEprb2xxTThDT2JheklaWlM5RkFwcllzdktSSll5NFRpdndPMjNqSkdpSGZ2UWxsY2NrOVVLbFVZUm5lamxDSjJCemxRWGlQamlKY1JRR21nNA&q=http%3A%2F%2Forcasound.net%2F&stzid=UgznOxvRMpv6g0l5RMB4AaABAg) -- “Orcasound: open source code to listen live to the Salish Sea and conserve Southern Resident killer whales”

[00:31:07](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=1867s) Maria Baron Palamar, Resolve Conservation -- “Is sound worth a thousand words? How listening to whale vocalizations (and songs) affect people's behavior towards conservation”

[00:41:34](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=2494s) Virgil Zetterlind, [Conserve.io](https://www.youtube.com/redirect?event=comments&redir_token=QUFFLUhqazk3dWpVYjhBN1FxdVE3Nm4yRF9lU3NpV04yUXxBQ3Jtc0tsa1ZBRDJIX3pvMDFXNDJRQUNJY01iOVQ0X05MbGR0dlJMQ1VzbEg5TlpXWEtBUWZnVTJyVWFjNlpwWUxac0VEdEFsbmwzR2RJajlXN3ozaDZGblllS3QzRWdjV0hZQmVUcHIwVXd4TUFYWVpodm5HQQ&q=http%3A%2F%2Fconserve.io%2F&stzid=UgznOxvRMpv6g0l5RMB4AaABAg) -- “Whale Alert: Empowering the Public to Help Whales Through Awareness, Compliance, and Sightings”

[00:51:46](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=3106s) Scott Veirs for Nick Byrne, Peter Ince, and Ali Alaydrus, TypeHuman -- “Acartia.io: a distributed data cooperative for sharing animal location data across the Salish Sea, from orcas to zooplankton” ([Slides.com deck](https://slides.com/scottveirs/code-655178) | [PDF deck](https://drive.google.com/file/d/104vXtiNr_W1zYwi2AP-GKbAgkf9fQm-u/view?usp=drive_link))

[01:05:15](https://m.youtube.com/watch?v=7JkY_O7f_O8&t=3915s) Discussion for ~25 minutes
