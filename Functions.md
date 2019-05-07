# List of all available functions

## Constructor

### Animator (const char* AnimatorName, unsigned int NumOfFramesPerRow, unsigned int NumOfRows, unsigned int Speed, bool bPlayInReverse = false, bool bContinuous = false, bool bLooping = true);  
 
**_AnimatorName_**: A name the animator will be identified by.  
**_NumOfFramesPerRow_**: The amount of frames/columns in a row.  
**_NumOfRows_**: The amount of rows in the sprite sheet.  
**_Speed_**: The animation speed in frames per second.  
**_bPlayInReverse_**: Should the animator play the sprite in reverse play mode?  
**_bContinuous_**: Should the animator automatically go to the next row in the sprite sheet?  
**_bLooping_**: Should the animator loop indefinitely? 

## Setters
### void AssignSprite(const Texture2D& Sprite);
_Sprite_: The sprite the animator will use.  
### void SetLooping(const bool bLooping);
_bLooping_: Set whether the animator should loop.  
### void SetContinuous(bool bIsContinuous);
_bIsContinuous_: Set whether the animator should go to the next row in the sprite sheet.  
