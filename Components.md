# Components

Components are various building blocks that are used to create Game Objects, such as sprites, tile grids, and sounds. 

## List of Components

* [Component](https://github.com/Warhead51707/SerpentEngine/wiki/Components#class-component)
* [Sprite](https://github.com/Warhead51707/SerpentEngine/wiki/Components#class-sprite)
* [SpriteSheet](https://github.com/Warhead51707/SerpentEngine/wiki/Components#class-spritesheet)
* TileGrid
* [Collision](https://github.com/Warhead51707/SerpentEngine/wiki/Components#class-collison)
* Sound
* Tile
* TileSet

***


# Class Component

Component is the base class for all components, and includes the base properties and methods for one.

## Properties


### GameObject
The parent game object of the component.

`public GameObject GameObject { get; private set; }`


### SubComponents
List of the component's sub components.

`public ComponentList SubComponents { get; private set; } = new ComponentList();`



### Enabled
Whether the component is enabled.

`public bool Enabled { get; set; } = true;`

### Visible
Whether the component is visible.

`public bool Visible { get; private set; } = true;`

## Methods

### Component()
Initializes the Component.
 
`public Component(bool visible)`

### Add()
Adds a Sub Component to the Component's `SubComponents`.

`public virtual void Add(GameObject gameObject)`

### Update()
Updates the Component

`public virtual void Update()`


### draw()
Draws the component and It's Sub Components.

`public virtual void Draw()`


***


# Class Sprite

Inherits: Component

Sprite is a component used to draw a graphic.

## Properties

### Path
The path to the sprites texture file.

`public string Path { get; private set; }`

### Scale
The scale of the sprite.

`public Vector2 Scale { get; set; } = Vector2.One;`

### Coordinates
The coordinate of the sprite in the texture.

`public Vector2 Coordinates { get; set; } = Vector2.Zero;`

### Rotation 
The rotation of the sprite.

`public float Rotation { get; set; } = 0f;`

### Layer 
The layer which is the sprite is on.

`public float Layer { get; set; } = 0f;`

## Methods

### Sprite()
Initializes the Sprite.
 
`public Sprite(string path)`

### Clone()
Returns a clone of the Sprite.

`public Sprite Clone()`


### draw()
Draws the component and It's Sub Components.

`public virtual void Draw()`

### draw(tileSize, size)
Draws the component and It's Sub Components.

`public virtual void Draw(Vector2 tileSize, Vector2 size)`

***

# Class SpriteSheet

Inherits: Component

Spritsheet is a component used to draw a Sprite from a sheet of textures.

## Properties

### CurrentSprite 
The current Sprite the SpriteSheet is drawing.

`public Sprite CurrentSprite { get; set; }`

### Size
The size in tiles of the full sheet.

`public Vector2 Size { get; set; } = Vector2.Zero;`

### TileSize
The size of each tile in the sheet.

`public Vector2 TileSize { get; set; } = Vector2.Zero;`

## Methods

### SpriteSheet(path, tileSize, size)
Initializes the SpriteSheet.

`public SpriteSheet(string path, Vector2 tileSize, Vector2 size) : base(true)`

### ChangeCoordinates(coordinates)
Changes the coordinates of the current sprite.

`public void ChangeCoordinates(Vector2 coordinates)`

`public void ChangeCoordinates(int coordinates)`

### Draw()
Draws the current sprite.

`public override void Draw()`

***

# Class Collision

Inherits: Component

Collison is a component used to detect a collision between Game Objects.

## Properties





