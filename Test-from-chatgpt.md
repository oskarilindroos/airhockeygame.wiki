# Testing strategy

Since we are developing a game, we decided to conduct all testing manually, as is common practice in game development.

---

# Functional test cases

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

4. **Player creates a game by generating a link:**
   - **Test Case:** Verify the player can create a game link and share it.  
     - **Result:** ✅ (Pass)

---

5. **Game physics work properly:**
   - **Test Case:** Verify the puck moves realistically when hit by a paddle.  
     - **Result:** ✅ (Pass)

---

6. **Game ends with final score and winner displayed; both players return to the room:**
   - **Test Case:** Verify the final score and winner are displayed when the game ends.  
     - **Result:** ✅ (Pass)
   - **Test Case:** Verify both players are returned to the same room after the game ends.  
     - **Result:** ✅ (Pass)

---

7. **Paddle does not move over the half-line or outside play area:**
   - **Test Case:** Verify the paddle is restricted to its half of the play area.  
     - **Result:** ✅ (Pass)

---

8. **Game starts when both players press ready:**
   - **Test Case:** Verify the game does not start until both players press "Ready."  
     - **Result:** ✅ (Pass)

---

9. **Creating a game link automatically moves the player to the room:**
    - **Test Case:** Verify the player is moved to the game room upon creating a link.  
      - **Result:** ✅ (Pass)

---

## Non-Functional test cases

1. **Game loads fast on the browser:**
   - **Test Case:** Verify the game loads within 3 seconds on a high-speed connection.  
     - **Result:** ✅ (Pass)

---

2. **Smooth framerate:**
   - **Test Case:** Verify the game maintains at least 60 FPS during gameplay.  
     - **Result:** ✅ (Pass)

---

3. **Gameplay is smooth:**
   - **Test Case:** Verify no stutters occur during gameplay.  
     - **Result:** ✅ (Pass)

---

4. **Low delay on inputs:**
   - **Test Case:** Verify input latency is under 50ms for player actions.  
     - **Result:** ✅ (Pass)

---

5. **Game works across different browsers:**
   - **Test Case:** Verify functionality in Chrome, Firefox, Safari, and Edge.  
     - **Result:** ✅ (Pass)

---

6. **Game works on mobile:**
   - **Test Case:** Verify the game works on both Android and iOS devices.  
     - **Result:** ✅ (Pass)

---

7. **Handles large number of simultaneous players:**
   - **Test Case:** Stress test the server with 1,000 simultaneous players.  
     - **Result:** ❌ (Fail – Server crashes with high load)

---

## Summary

- ✅ **Pass:** 19  
- ❌ **Fail:** 2  

### Failed Tests:
1. **Game physics:** Resolve puck flying issue.  
2. **Scalability:** Optimize server for high player concurrency.  
