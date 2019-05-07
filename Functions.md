# List of all available functions

## Constructor

### Animator 
    (
        const char* AnimatorName, 
        unsigned int NumOfFramesPerRow, 
        unsigned int NumOfRows, 
        unsigned int Speed, 
        bool bPlayInReverse = false, 
        bool bContinuous = false, 
        bool bLooping = true 
    )
 
**_AnimatorName_**: A name the animator will be identified by.  
**_NumOfFramesPerRow_**: The amount of frames/columns in a row.  
**_NumOfRows_**: The amount of rows in the sprite sheet.  
**_Speed_**: The animation speed in frames per second.  
**_bPlayInReverse_**: Should the animator play the sprite in reverse play mode?  
**_bContinuous_**: Should the animator automatically go to the next row in the sprite sheet?  
**_bLooping_**: Should the animator loop indefinitely? 

## Setters
### void AssignSprite
    (        
        const Texture2D& Sprite 
    )  
**_Sprite_**: The sprite the animator will use.

***

### void SetLooping
    (
        const bool bLooping
    )
**_bLooping_**: Set whether the animator should loop.  

***

### void SetContinuous
    (
        const bool bIsContinuous
    )
**_bIsContinuous_**: Set whether the animator should go to the next row in the sprite sheet.  

## Getters
### unsigned int GetTotalFrames() const;
**_Returns_**: The total amount of frames in the sprite-sheet.  
### unsigned int GetTotalRows() const;
**_Returns_**: The total rows in the sprite-sheet. 
### unsigned int GetTotalColumns() const;
**_Returns_**: The total columns per row. 
### unsigned int GetCurrentFrame() const;
**_Returns_**: The current frame the animator is on. (Zero based) 
### unsigned int GetCurrentRow() const;
**_Returns_**: The current row the animator is on. (Zero based) 
### unsigned int GetCurrentColumn() const;
**_Returns_**: The current column the animator is on. (Zero based) 
### unsigned int GetTotalTimeInFrames() const;
**_Returns_**: The total time the animation will take to finish in frames. 
### unsigned int GetTimeRemainingInFrames() const;
**_Returns_**: The time remaining in frames. 
### float GetTotalTimeInSeconds() const;
**_Returns_**: The total time the animation will take to finish in seconds. 
### float GetTimeRemainingInSeconds() const;
**_Returns_**: The time remaining in seconds. 
### const char* GetName() const;
**_Returns_**: The name of the animator. 
