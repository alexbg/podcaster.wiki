# Layout Components

# Main Layout Component

Is the layout used in the Main Page

**Components in it**
- Header
- outlet (react router component)

# Detail Layout
Is the layout used in the Detail and Episode Components

**Componentes in it**
- Header
- Side Panel

# Main Componentes

## Main

Componente for the Main page 

**Data:**
- podcasters context

## Detail
Component for the Detail Page

**Data:**
- Podcasters context
- podcaster episodes
- Amount of episodes

## Episode
Componente for the Episode Page

**Data:**
- Podcasters context
- podcaster episode (is going to use the cache, get the episode id from the url)

# Childrens Components

## Podcaster
The panel with the imagen and title in the grid view

**Where is used (Components)**
- Main

**Data:**
- podcaster image
- Podcaster title
- Podcaster Author

## Side Panel
The side panel that show the podcaster information

**Where is used**
- Detail
- Episode

**Data**
- podcaster image
- podcaster title
- podcaster author
- podcaster description

## EpisodesList
List with all episode of the podcaster

**Where is used**
- Detail

**Data:**
- Podcaster Information
- Amount of Episodes
- Episodes (title, date, duration)

## Header
It is the header of the web, is always visible

**Where is used**
- MainLayout

**Data**
- context (to get the isLoadingPage)




