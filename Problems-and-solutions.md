# Problems
1. I can not use React query or Redux rtk, so I have to create a hook that check the indexedb and if it is empty or the data is invalid, get, make the request, do the factory and save it in the indexedb and in the cache.
2. The filter must search the podcaster in the cache by name and description without waiting or pressing any key so it may block the interface
3. Showing a grid with many podcaster can be a problem for performance
4. Showing a big list of episodes can be a problem For performance
5. Refresh or load the podcaster in the indexedb from the api, it has to check if it has to refresh the data in ten indexedb.

# Solutions
First of all, the information is going to be saved in indexedb and I am going to use the library [dexejs](https://dexie.org/)

1. To solve this, I am going create a global context where only save the meta information of the podcasters, without the episodes. When it go to a detail, it is going to get the id from the url and will get the data podcaster data from the context and the episodes from the indexedb or the external (global but is not the context) cache where I am going to save the episodes by ID.
2. I will use the <Suspense>, transition hook and deferredValue to solve this
3. I can use two things, one is get the podcaster by pagination and the other one is the Virtualized List to show only visibled podcasters
4. The same as the problem 3, but maybe only the Virtualized List
5. I am going to get the information from the database, I will check if today was already refreshed or not. So I will save the last time cached date in the indexedb and a attribute to know if it was already refreshed, this attribute will be save in the context too to not check the database all the time.

# Thoughts
1. The Side Panel Component needs the context information, but maybe I can pass by props. It is in the layout, I could pass the props 
through the layout
2. The Detail Component where the are the episodes, can by load by Import() to split code
3. The same with the Episode Component, I can use the Import() to split code
4. The blue loading indication at top right on the header, is used when a new page is loaded (Main, Detail, Episode), to control this I am going to create another context exclusive only for global loading states, so the rest of the components won't re-render when it context is changed




