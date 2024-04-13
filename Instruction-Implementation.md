  - Did initial `xor` implementation                                                
  - `ld` probably next                                                              
  - Why are we hitting an `FF` `RST $38`, apparently that isn't right per           
    [StackOverflow](https://retrocomputing.stackexchange.com/questions/15116/how-does-the-rst-operation-of-gameboy-sharp-lr35902-work)
  - Fixed, wasn't adding enough to PC                                               
  - Added all `ld < 0x80`                                                           
  - Added inc/dec                                                                   
  - Added helper function for incrementing PC                                       
  - I think I'll move memory access over to a function so I can add special cases
  - Added read/write byte/Word and associated testing, I figure it will be useful
    when we have to add special handling for certain memory locations               
  - Added condition code enums in prep for `jr` instruction                         
  - Added `DI`/`EI`                                                              
  - `LDH (a8),A`, `LDH A,(a8)`, `LD (a16),A`, `LD A,(a16)`                       
  - Added `CP`                                                                   
  - Use Zig's wrapping addition/subtraction?  Also, saturation adding o.O?       
  - Oh, `orelse`, I keep forgetting how cool Zig is                              
