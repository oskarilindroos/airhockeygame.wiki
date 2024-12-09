# Testing strategy

Since we are developing a game, we decided to conduct all testing manually, as is common practice in game development.

---
# Requirement verification

## Functional test cases

1. **Player moves puck using mouse or finger:**
   - **Test Case:** Verify that the player can control the puck using a mouse on a desktop.  
     - **Result:** ✅ (Pass)
   - **Test Case:** Verify that the player can control the puck using a finger on a touch device.  
     - **Result:** ✅ (Pass)

---

2. **Player wins by scoring 5 goals or having more points when the timer runs out:**
   - **Test Case:** Verify the player wins when they score 5 goals before the opponent.  
     - **Result:** ✅ (Pass)
   - **Test Case:** Verify the player wins when they have more points than the opponent at the 5-minute mark.  
     - **Result:** ✅ (Pass)

---

3. **Player joins a game through a link:**
   - **Test Case:** Verify a player can join a game room by clicking a link.  
     - **Result:** ❌ (Fail)

---

4. **Game physics work properly:**
   - **Test Case:** Verify the puck moves realistically when hit by a paddle.  
     - **Result:** ✅ (Pass)

---

5. **Game ends with final score and winner displayed; both players return to the room:**
   - **Test Case:** Verify the final score and winner are displayed when the game ends.  
     - **Result:** ✅ (Pass)
   - **Test Case:** Verify both players are returned to the same room after the game ends.  
     - **Result:** ✅ (Pass)

---

6. **Paddle does not move over the half-line or outside play area:**
   - **Test Case:** Verify the paddle is restricted to its half of the play area.  
     - **Result:** ✅ (Pass)

---

7. **Game starts when both players press ready:**
   - **Test Case:** Verify the game does cannot be started until both players are "Ready."  
     - **Result:** ✅ (Pass)

---

8. **Creating a game link automatically moves the player to the room:**
    - **Test Case:** Verify the player is moved to the game room upon creating a link.  
      - **Result:** ✅ (Pass)

---

## Non-Functional test cases

1. **Game loads fast on the browser:**
   - **Test Case:** Verify the game loads reasonably fast.  
     - **Result:** ✅ (Pass)

---

2. **Smooth framerate:**
   - **Test Case:** Verify the game maintains a smooth framerate during gameplay.  
     - **Result:** ✅ (Pass)

---

3. **Game works across different browsers:**
   - **Test Case:** Verify functionality in Chrome, Firefox and Edge.  
     - **Result:** ✅ (Pass)

---

4. **Game works on mobile:**
   - **Test Case:** Verify the game works on both Android and iOS devices.  
     - **Result:** ✅ (Pass)

---

5. **Handles large number of simultaneous players:**
   - **Test Case:** Stress test the server with a large amount of simultaneous games running at once.  
     - **Result:** ❌ (Fail)

---

## Summary

- ✅ **Pass:** 14  
- ❌ **Fail:** 2  

### Failed Tests:

1. **Player joins a game through a link:** Not implemented.  
2. **Handles large number of simultaneous players:** The specs on the server running on Oracle Cloud aren't that great, also the server-side code could definitely be optimized more.  