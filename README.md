
## Listenarr

Migrated to https://codeberg.org/fortera/listenarr

Music discovery tool that provides recommendations through the ListenBrainz Labs similar-artists API, based on artists in Lidarr and feeding these recommendations back into Lidarr.<br />
Forked from [Lidify](https://github.com/TheWicklowWolf/Lidify).

### Setup

Listenarr can be run natively or through a container.<br />
To run natively, install dependencies and run `src/Listenarr.py`, or run the app through Gunicorn (see Dockerfile for recommended Gunicorn flags).<br />
To run as a container, use the image `ghcr.io/andrewtwelch/listenarr:latest` or use the `docker-compose.yml` file. The `main` tag is also available, following the `main` branch.

### Configuration

Once you have started Listenarr, click the settings cog in the top right corner.<br />
Enter your Lidarr address and API key, then click Test to confirm connectivity and load options for Root Folder, Quality Profile and Metadata Profile.<br />
Tick Search for Missing Albums if you want Lidarr to automatically search for releases when an artist is added.<br />
Tick Auto Start and set a delay if you want Listenarr to automatically start a search with all artists when opened.<br />
Light/Dark Mode can be toggled in the bottom right corner.<br />
Click Save to save all settings.

### Usage

Click the sidebar button in the top left to open the sidebar.<br />
Click the Get Lidarr Artists button to pull artists from your Lidarr instance.<br />
Select any number of artists, then click Start to have Listenarr give you a list of recommended artists to add.<br />
Once recommended artists show up, you can click Add to Lidarr to add an artist, or View on ListenBrainz to see more info about the artist.

### Contributing

Happy to take pull requests to the dev branch, however any pull requests believed to be written using AI must be declared as such and may be declined at maintainer discretion.<br />
Alternate sources for recommendations will only be considered if MusicBrainz IDs for artists can be used and returned (to guarantee correct artist matches).<br />
No AI features will be added to Listenarr.
