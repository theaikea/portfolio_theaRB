<template>
  <div
    ref="canvasContainer"
    class="fixed top-0 left-0 w-full h-screen overflow-hidden "
  ></div>
</template>

<script>
import p5 from "p5";

export default {
  mounted() {
    this.sketch = new p5(this.createSketch, this.$refs.canvasContainer);
    window.addEventListener("resize", this.handleResize);
  },
  unmounted() {
    window.removeEventListener("resize", this.handleResize);
    this.sketch.remove(); // Cleanup p5 instance
  },
  methods: {
    createSketch(p) {
      let angleX1 = 0;
      let angleY1 = 0;
      let angleZ1 = 30;
      let angleX2 = 60;
      let angleY2 = 0;
      let angleZ2 = 60;
      let sensitivity = 0.003;
      let canvas;
      let sphereSize1, sphereSize2;

      const updateSphereSizes = () => {
        let baseSize = Math.min(p.windowWidth, p.windowHeight);
        sphereSize1 = baseSize * 0.35;
        sphereSize2 = baseSize * 0.6;
      };

      // Orthographic camera: on-screen size equals the real radius,
      // so nothing gets stretched toward the edges by perspective
      const applyCamera = () => {
        p.ortho(-p.width / 2, p.width / 2, -p.height / 2, p.height / 2, -5000, 5000);
      };

      p.setup = () => {
        canvas = p.createCanvas(p.windowWidth, p.windowHeight, p.WEBGL);
        applyCamera();
        updateSphereSizes();
      };

      p.draw = () => {
        p.background("#F3F4F6");
        p.noFill();

        // Update rotation angles
        angleX1 += sensitivity * (p.pmouseY - p.mouseY);
        angleY1 += sensitivity * (p.pmouseX - p.mouseX);
        angleZ1 += sensitivity * (p.pmouseX - p.mouseX);

        angleX2 += sensitivity * (p.pmouseY - p.mouseY);
        angleY2 += sensitivity * (p.pmouseX - p.mouseX);
        angleZ2 += sensitivity * (p.pmouseX - p.mouseX);

        let moveUpAmount = -p.height * 0.01; // Moves spheres slightly up

        // Inner sphere: black, thin
        p.stroke(0);
        p.strokeWeight(1);
        p.push();
        p.translate(0, moveUpAmount);
        p.rotateX(angleX1);
        p.rotateY(angleY1);
        p.rotateZ(angleZ1);
        p.sphere(sphereSize1);
        p.pop();

        // Outer sphere: red, thicker
        p.stroke("#DC4E36");
        p.strokeWeight(1.5);
        p.push();
        p.translate(0, moveUpAmount);
        p.rotateX(angleX2);
        p.rotateY(angleY2);
        p.rotateZ(angleZ2);
        p.sphere(sphereSize2);
        p.pop();
      };

      this.handleResize = () => {
        if (canvas) {
          p.resizeCanvas(p.windowWidth, p.windowHeight);
          applyCamera(); // resizing resets the camera, so reapply ortho
          updateSphereSizes();
        }
      };
    }
  }
};
</script>
