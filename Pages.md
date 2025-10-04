The app is divided by pages

# Main
_Url: /_

It is the main page, where the user can see the 100 podcasters

Features:
- Show the 100 podcaster
- Filter by name and description
- Show the amount podcasters
- Show a grid view with podcasters where you can click on one and go to the detail of that podcaster, it has to show the image of the podcaster

# Detail
_Url: /podcast/{podcastId}_

It is the Detail page for the podcaster where you can see the episodes and information about the podcaster

Features:
- Show a side panel with the information of that podcaster (image, title, description)
- Show the amount of episodes
- Show the episode list (title, date and duration)

# Episode
_Url: /podcast/{podcastId}/episode/{episodeId}_

It is the episode page, where you can see the information about the podcaster, the episode and play the episode

Features:
- Show the same panel as Detail
- Show the episode title, description and the sponsor (if it exists)
- Be able to play the episode