### A step by step to get AI navigation working in each scene.

1. Add NavMeshPrefab to the scene.

2. In the Grid object, select both the Ground and Walls and add a NavMeshModifier script.

3. Check "Override area" in the NavMeshModifier.

4. For Walls, set the "Area Type" to "Not Walkable".

5. For Ground, set the "Area Type" to "Walkable".

6. Select all obstacles (breakable rocks, etc.. that enemies shouldn't be able to walk through) and add a NavMeshObstacle script.

7. Go to the NavMeshPrefab that was added and click "Bake". Should be able to see the NavMesh now. To get this to work optimally, we 
   need to scale the grid to (3,3,1), the grid is too tight as is for the NavMesh baking algorithm to allow enemies to walk through 1 tile wide 
   corridors.

Navigation should now work with the EnemyPrefab.

