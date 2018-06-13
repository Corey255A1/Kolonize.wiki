## Packet Protocol
### Examples
To get the cell types of all the cells in a region

**Header**
* PacketType = REQUEST
* DataType = REGION_INFO

**Packet** RegionInfo  
* x1 = TopLeft X
* x2 = BottomRight X
* y1 = TopLeft Y
* y2 = BottomRight Y

**Server Response**

Remaining Cells will count down from the total cells that will be sent to 0

**Header**
* PacketType = REQUESTED
* DataType = CELL_INFO

**Packet**  
CellInfo
* remainingCells = N-Number of Cells Sent
* cellType = WorldConstant
* x = Cell X
* y = Cell Y


## Constants
**PacketTypes**  
        REQUEST = 0  
	REQUESTED = 1  
	SET = 2  
	UPDATE =3  
	
**DataTypes**  
	WORLD_INFO = 0  
	REGION_INFO = 1  
	CELL_INFO = 2  
	PLAYER_INFO = 3  
	PLAYER_CONTROL = 4  
	OBJECT_INFO = 5  

**WorldConstants**  
	byte SPACE = 0  
	byte WATER = 1  
	byte SAND = 2  
	byte DIRT = 3  
	byte ROCK = 4  
	byte LAVA = 5  
	byte ICE = 6  

## Packet Layouts
**Header**  
	byte packetType  
	byte dataType  

**WorldInfo**  
	Header header  
	int width  
	int height  

**CellInfo**  
	Header header  
	int remainingCells  
	byte cellType  
	int x  
	int y  

**RegionInfo**  
	Header header  
	int x1  
	int x2  
	int y1  
	int y2  

**ObjectInfo**  
	Header header  
	char[32] id  
	int objecttype  
	int x  
	int y  
	float vx  
	float vy  

**PlayerInfo**  
	Header header  
	char[32] id  
	char[32] key  
	int x  
	int y  
	float vx  
	float vy  
		
**PlayerControl**  
	Header header  
	char[32] id  
	char[32] key  
	int direction  
	int paces  



