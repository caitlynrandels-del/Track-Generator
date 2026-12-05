# OROBORO // DYNAMIC TRACK ENGINE GENERATOR
**Architecture:** Bounded Spline Generation & Procedural Vector Pipeline  
**Component:** Stateful Track Morphing & Spatial Constraint Matrix  

---

## 1. Overview
The **Dynamic Track Engine Generator** is the procedural core behind the Oroboro visualizer environment. It computes smooth, looping 3D vector paths on the fly, ensuring that newly generated Line Rider tracks remain within safe spatial boundaries while adapting dynamically to live performance triggers or state changes.

---

## 2. Technical Specifications
- **Spatial Bounding Matrix:** Enforces strict boundary coordinates (`x`, `y`, `z`) to prevent vector extrusion outside the camera's active rendering frustum.
- **Spline Interpolation:** Utilizes Three.js `CatmullRomCurve3` algorithms to convert raw randomized control points into continuous, high-fidelity tube geometries.
- **Seamless Loop Closure:** Automatically appends origin vector alignment to terminal nodes, ensuring continuous, unbroken traversal loops for the visualizer character.

---

## 3. Implementation Script (JavaScript)

```javascript
/**
 * OROBORO DYNAMIC TRACK GENERATOR ENGINE
 * Generates custom CatmullRom spline vectors within defined spatial boundaries.
 */

class OroboroTrackGenerator {
    constructor(boundaries = { xMin: -50, xMax: 50, yMin: -2, yMax: 35, zMin: -30, zMax: 30 }) {
        this.bounds = boundaries;
        this.activePoints = [];
    }

    // Generate a secure, bounded random float between min and max
    _randomRange(min, max) {
        return min + Math.random() * (max - min);
    }

    /**
     * Generates a new sequence of track nodes adhering strictly to system boundaries.
     * @param {number} nodeCount - Total control points for the curve
     * @returns {Array<THREE.Vector3>} Array of valid 3D coordinates
     */
    generateTrack(nodeCount = 8) {
        this.activePoints = [];
        
        for (let i = 0; i < nodeCount; i++) {
            // Keep points fluid yet safely contained within stage dimensions
            const x = this._randomRange(this.bounds.xMin, this.bounds.xMax);
            const y = this._randomRange(this.bounds.yMin, this.bounds.yMax);
            const z = this._randomRange(this.bounds.zMin, this.bounds.zMax);
            
            this.activePoints.push(new THREE.Vector3(x, y, z));
        }

        // Ensure path loops smoothly back to origin sector
        if (this.activePoints.length > 0) {
            this.activePoints.push(this.activePoints[0].clone());
        }

        return this.activePoints;
    }

    /**
     * Binds generated track directly to an existing Three.js scene and mesh reference.
     */
    updateSceneTrack(scene, oldMesh, curve) {
        if (oldMesh) scene.remove(oldMesh);

        const newGeometry = new THREE.TubeGeometry(curve, 200, 0.4, 8, true);
        const newMaterial = new THREE.MeshBasicMaterial({
            color: 0x00f3ff,
            wireframe: true,
            transparent: true,
            opacity: 0.6
        });

        const newMesh = new THREE.Mesh(newGeometry, newMaterial);
        scene.add(newMesh);
        return newMesh;
    }
}

// --- EXECUTION EXAMPLE ---
// const generator = new OroboroTrackGenerator();
// const rawPoints = generator.generateTrack(9);
// const dynamicCurve = new THREE.CatmullRomCurve3(rawPoints, true);
```

## Copyright / License
Copyright (c) 2026 Caitlyn Connor Randels. All rights reserved.

Viewing and interacting with the site at https://ccrandels.com/ is permitted. Copying, modifying, redistributing, or reusing the code, design, data, or concepts (including Oroboro, Orb logic, Unified System, and RMF) without written permission is prohibited.
