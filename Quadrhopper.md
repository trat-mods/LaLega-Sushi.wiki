### Obtaining
![quadrhopper](https://user-images.githubusercontent.com/31132987/80294001-3e9acb00-8765-11ea-943f-e726f7833d1c.png)

### Functionality
The Quadrhopper is used to basically transfer multiple items with one hopper.  
They have **4** dedicated slots and a transfer cooldown of **6** ticks.    
The transfering of the items happens with a **Round Robin** scheduling: in cycle, every non-empty slot will transfer the item.  
Quadrhoppers can be deactivated with a redstone signal.

**Understanding the functionality with an *example***:    

We have a normal hopper draining a chest on top of it and pointing towards a Sushi Crafter. We want to be able to transfer ingredients inside the crafter.   
If we put **6** stacks of rice in the chest, and **2** of Sashimi Sake (in order to craft Nigiri Sake), the hopper will fill with 5 stacks of rice. However, since hoppers transfer the first non empty slot, it will fill the crafter with one stack of rice and then, since the crafter cannot accept rice in any other slot, it will stop transfering, so the sashimi will remain in the chest and never make its way into the crafter.   

Quadrhoppers instead can be thought as 4 different hoppers merged into one: the Quadrhopper has **4** slots and each slots is dedicated to an item type, that means that if the first slot is occupied by rice, any other slot won't be able to accept rice. If in the previous case we use a Quadrhopper, it will fill only its first slot with rice and, once the crafter has been filled with rice, the Quadrhopper will drain the next item from the chest and, since the rice dedicated slot can only be one, it will drain the Sashimi Sake and transfer it into the crafter. 

