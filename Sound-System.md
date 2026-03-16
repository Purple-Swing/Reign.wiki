Reign's sound system is simple, yet expansive. It is programmed in a way that makes it easy to add new sounds with unique identifiers whenever you please.

<hr> 

### Sound Groups
The **Sound System** in the Reign prefab contains the **SoundGroup_Sounds** variable that requires a type of **SoundGroup **to work.
**SoundGroups **contain a list of Sounds, which are made of **names (strings) and clips (AudioClips)**.

By adding a new sound to a **SoundGroup** — clicking the plus icon on the List_Sounds in the SoundGroup — you can **add a name and clip**.

Then, the sound is accessible from any script that interacts with the **SoundSystem**.

<hr>

### Sound Playbackers
**Sound Playbackers** require an **AudioSource**, they have functions **PlayOneShot()** and **Play()** which take strings as parameters. These strings are directly equivalent to the names of the sounds in the SoundGroup.
Adding a sound with the name "MySound" to a **SoundGroup** and calling **PlayOneShot("MySound")** in a **SoundPlaybacker** means the audio will play from the **AudioSource** on the same **GameObject** as the **SoundPlaybacker**.