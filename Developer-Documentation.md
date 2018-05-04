Developer Documentation for Gold Team’s Rolled War II as of Alpha Release

Project is developed in Unity using C#
Platforms currently supported:
	Window, Linux32, Linux64
	

Player Movement and Controls:
	W/S will move the player forward and backwards. A/D will move the camera left and right. E will switch weapons, G will throw a grenade and Esc will pause the game.

	Player Prefab:
		MattPlayer:
			The Parent Gameobject contains all the necessary scripts and components. 
It’s children are as follows:
				Cube This is a placeholder for all weapons
				Inventory The players inventory GUI
				Guy and shoulder.r The model for the actual player
				WheelChair The wheelchair model
				Sphere and Sphere 1 are the eyes of the player
			

Weapons:

	Prefabs:
		Each weapon prefabs have 2 gameobjects. The parent that is the actual model and the child labeled “Trigger”. The child is an empty game object that has the GunComponent script and a box collider. 
	
	Inventory System:
	Prefabs: Inventory, An empty game object with a canvas child containing a slot 
for each gun and grenade.
Scripts:
InventorySystem:

Public Variables:
One for each weapon system these are already assigned in the Inventory prefab

Private Variables:
Ammo Limit and Clip size for each weapon. 
private string[] slots an Array corresponding to each inventory slot.
private Hashtable map an Hash Table with the key as the weapon ID and value as an ArrayList with index in slots, ammo in clip, total ammo in reserves.

The Player begins with only a pistol in the first slot and grenade in the last. The other weapons are ordered based on when they were obtained and not by id. The weapon id is set in the gun component script that each weapon has including grenades. The id’s are already set in the prefabs for each weapon

Any other variables are used in specific functions see the comments in Inventory System for more information.

Functions:

Format Formats the string that will be placed into slots and displayed

void Start() Initializes map and slots

void Update() Sets the actual Canvas text to the strings in slots. Finds the player and creates the first pistol if needed

public void Add(int id) Is called when a weapon is picked up, this will either add the weapon to the inventory or refill ammo, depending on if the player already has that gun or not.

public bool Fire() Called by weapon mechanics script. This function determines if there is a enough ammo left to shot. If there is it removes 1 from the ammo, reloads if necessary and returns true. Else returns false. In the case of the grenade it will also call throw grenade from the GunComponent script.

public int switchWeapon()Finds the next available gun ID calls setWeapon and returns the new ID.

void setWeapon(int id) Takes a gun ID and replaces the player current weapon with the one corresponding to the passed ID. The weapons are clones of the weapon prefabs.

//This function is no longer in use as of Alpha Release
public void setNextGrenade(bool next) sets the variable nextGrenade to next nextGrenade controls how often you can throw grenades

public GameObject getGrenadePrefab() returns grenade prefab

public bool HasAmmoLeft(int id) returns true if there is ammo left for that gun
											


	Fire Rates:
		Script: WeaponMechanics.cs

                Prefab: AK47, Grenade, Pistol, Shotgun, SMG, Sniper

		Functions:
		void Start() Gets the player’s inventory
		void Update() Called every frame, checks if the player is switching weapons with the ‘e’ key, if they’re pressing the LMB down for selected weapons (semi-automatic fire), and if they’re holding the LMB down for selected weapons (automatic fire).
		IEnumerator waitForNSeconds(float N) Calls the shoot() function (to take ammo from Inventory), sets a boolean variable to false for weapon cooldown (can not fire if false), delays the function by N seconds, re-sets the boolean to true, and exits the function.
                void Shoot() Checks if there's ammunition left in the current slot of the inventory, and removes a bullet if so.  Also plays an audio clip of a pistol gunshot.
                void cmdShoot(Vector3 pos, Vector3 rot) Function that takes in two vector3's (a position and a rotation value), and compares the tag of the receiver of the shots to Player and Monster, and will take 100 health from the player and monster, respectively.

               Private Variables:
    private bool weaponCooled = true: Bool variable to determine whether or not the weapon has cooled down directly after firing
    /*Fire rates (in seconds) of each of the 6 weapons.*/
    private float pistolFireRate
    private float shotgun_fireRate
    private float sniper_fireRate
    private float AK_fireRate
    private float M4_fireRate
    private float grenade_fireRate
    private int curr: The currently selected weapon ID (0 through 5)
             IDs are as follows
                      Pistol: 0
                      Shotgun: 1
                      Sniper: 2
                      AK47: 3
                      M4: 4
                      Grenades: 5

               Public variables:
    Variables that denote Audio portions of the gun mechanics
        public AudioClip gun_shot
        public AudioSource source

Note: Inside Update(), Input.getMouseButtonDown(0) returns if the left mouse button (LMB) was PRESSED on the current frame, whereas Input.getMouseButton(0) returns if the LMB was HELD DOWN.

------------------------------------------------------------------------

	Weapon Switching:
		See Inventory System

	Grenade Throwing:
		Script:
		
		GunComponent:

		 public GameObject explosion Will be null for all other weapons, this is the prefab for the explosion.
    		private int grenade_damage The amount of damage dealt by the grenade
    		private float g_force Force applied when thrown
		public int id  The id of the weapon
                
	
		Functions: 
		
public int GetID() Returns ID associated with this weapon
public void setID(int new_id) Sets the ID
		
		Script:
		ThrowGrenade:
			void Update () calls void CmdThrowGrenade() if G is pressed
			void CmdThrowGrenade(Vector3 position, Quaternion rotation)
			This is a Server function, the server will spawn the grenade for all players and move it in the direction that the player who threw the grenade is facing.

AI:
	Monsters:
	Prefabs: Skeleton, Free Asset from Unity contains gameObject for each body part and it’s sword. Also has a box collider around it and an Animation Controller This should not be changed.

	Scripts: 
	SkeletonMovement: Controls the AI behavior. The AI’s use Unity’s nav mesh agent to move around set points, the order in which the points are traveled is random for each AI. When the AI sees a player they will chase it until either it or the Player dies. Upon death the AI will drop a pickup. The points are a child of the AIHandler
	
	Public Variables: speed, damage and hitpoints.

	Private Variables: bools that control which animation state the AI is in as well as the nav mesh agent, AIHandler and Hashes for the state transitions. Other variable are specific to functions. See comments in script for more information.

	Functions: 
	
	void Start() Initialize variables that are not set on definition
	void Update() Controller animator state transitions, See animator below for more information
	private bool InRange(int limit, Vector3 otherPos) Returns true if otherPos is within limit of this AI
	public void TakeDamage(int damage) Deals damage to the AI and determined if it should die.
	public void Set_direction(int d) Set by the AI Handler this is the direction the AI will follow the checkpoint object in AIHandler.

Animation:

		State Transitions are controlled by the above script and SkeletonAnimatorController. Each state is a different animation with the exception of Entry and Exit.
		Entry -> Run
                Run -> Stand
                Run ->Dead
                Stand -> Attack
                Stand -> Run
                Stand  -> Death
                Attack ->Stand
                Attack -> Death
                Death -> Exit

	Handler:
	The AIHandler controls the spawning of the AI as well as there direction, speed and drops.
	Prefab: AIHandler
		An empty game object with a child called checkpoints. All children of checkpoints are static empty game objects that lay out the path the AI will follow.
	Script:  AIHandler

		private int ai_limit   The number of AI’s allowed on the map at a time
		void Start () Creates the RNG and spawns the AI
		void create() Creates the number of AI’s needed assigning them a random, direction and spawn point. Any checkpoint is a possible spawn point.
		public void Signal_death(Vector3 create_pos)  Called by the Individual AI’s to let the handler know it has died. The handler then creates a random drop at the AI’s last position

Networking:

	Game Manager:
		This is a small script meant to handle the broader aspects of the multiplayer match.
		
Variables:
	String gameType: This is set to either TDM or FFA depending on what game mode is selected on creation of the match.
	Int numPlayers: This holds the number of players currently in the match

	Dictionary <int, int> playerDict: This holds each player index and their assigned team. The team will be 1 or 2 if the game mode is TDM or the player index if the game mode is FFA.

	NetworkManager manager:  This stores the network manager which gives the GameManager the number of players.


Functions:

void Update(): This is called every frame to check how many players are currently connected to the match. It only checks for the server, not the clients. Also this assigns each newly joined player’s team.

public void SetGameType(string type): This is called during the creation of the match to tell the GameManager what game mode the match is.

public string GetGameType(): This returns the current game mode.

public int GetNumPlayers(): This returns the number of players.

	Syncing:
		Player Movement:

In FPController, CmdUpdatePlayer(Vector3 pos, Quaternion rot) tells the server what “your” player’s position is. RpcUpdatePlayer(Vector3 pos, Quaternion rot) is the server telling every client where every other player was last seen and each player updates every other players position and rotation based off that information.
		Damage:

In FPController, public void TakeDamage(int damage) is responsible for telling a player when they have taken damage.
Shooting, and throwing grenades, at players and enemies call the TakeDamage function to apply damage to their target.
Grenades are synced by telling the server and each client that a grenade was spawned and applies the corresponding position, rotation and velocity.


GUI:
	All the GUI functionality is defined in MenuController.
	Variables:
bool inGame - This is used to disable the main menu when you join or create a game.
bool toggle - This is used to display the player menu while in a match by pressing escape.
GameObject mainMenu - This is the menu when you launch the game. It let’s you create a TDM or FFA match, join a match, and quit the game.
GameObject playerMenu - This displays the scoreboard and buttons to leave the match, show the controls and quit the game.

GameObject controllsMenu - This is the menu that shows the controls

GameObject gameOver - This is the GameObject that displays “Game Over”

private uint lobbySize - this is the max amount of players allowed per lobby.

private string lobbyName - this is the name of the lobby created. This is modified by an input field in game.

public GameObject lobbyListItemPrefab - this is the button prefab that is created when RefreshLobbies find's lobbies. These buttons, when pressed, connect the player to the lobby.

Text score - This holds the text for the scoreboard 

float joinTime - this is used to check if a client has spent too long trying to connect to a lobby.

	Functions:

public void CreateLobby() - Creates and hosts a lobby for up to 4 players to connect to.

public void ClearLobbyList() - Clear the list of lobbies, this is used with refresh lobbies so lobbies don't appear twice.

public void RefreshLobbies() - Gathers all the lobbies on the server and populates the lobby list.

public void SetCursor() - this toggles locking the cursor so it doesn't appear in game unless navigating menus.

public void Quit() - Quits the game

public void Disconnect(NetworkManager manager) - Disconnects the player from the match

public void Controls() - Displays the controls menu

public void ControllsBack() - Disables the controls menu and displays the player menu

public void GameOver() - Displays “Game Over”

public void Update() - This is used to check if the player is trying to open the player menu by pressing escape.

private bool OutOfBounds()- Returns true if the player is outside of the map.

void OnGUI() - Fades the camera when the player is out of bounds. Teleports the player back onto the map and fades the camera back in.

Environment:

	Elevators:
	When a player enters the bottom trigger object the elevator goes up. After a set amount of frames the elevator goes back down.
		Prefab:
			Contains a shaft, platform and empty trigger object
		Scripts: 
		PlatfomBehavior:
		public double limit; // How high the platform will go. The below must be set to false in order to change it.
    public bool useDefualtLimit;// Set to false if changing limit

    		public bool isSpike; //Check true if this elevator is in a spike pit
    		public GameObject spikeExit; // Not need if above is False
		void Start() Sets all platform values
		void LateUpdate() Moves platform up and down based on the state it is in
		public void Hit(ind id) if id==0 signals that the bottom platform trigger has been hit by the player. This is called by the Player
		


	Spike Pits:
		Prefabs:
		The spike pit prefab contains a  container for the pit, spikes and a trigger above the spikes, an exit and entrance with a trigger on the entrance. As well as its own elevator. The Spike Pits uses the same script as the elevator except isSpike is now true.  When the player encounters the trigger on entrance it’s script will make the entrance disappear so the player will fall onto the spikes and enter the spike trigger which causes the player to take continuous damage until they get off of the spikes. When the spike trigger is entered the entrance will reappear. Players will need to take the elevator in the pit back up. The only difference here is that when the Player hits the the bottom trigger the spike exit will also disappear until the player has left the pit.

	Pickups:
		Prefabs:
		Health, Speed Boost and One for each weapon. Everyone of these is surrounded by an empty game object with a trigger. When these triggers are encountered by the player the tags will be compared and the desired effects applied.
