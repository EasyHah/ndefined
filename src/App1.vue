<template>
  <div id="cesiumContainer" ref="cesiumContainer"></div>
</template>

<script setup>
import * as Cesium from 'cesium';
import './Widgets/widgets.css';
import { onMounted } from 'vue';

window.CESIUM_BASE_URL = '/';

onMounted(async () => {
  Cesium.Ion.defaultAccessToken =
    'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiIyZTFmMDI1YS05MTRkLTRhMzYtYTNiZi0wYmM2YTdlYjU5ODMiLCJpZCI6MjIwNDYzLCJpYXQiOjE3MTc2NTIwMDF9.U1PZjG0GiZdXjIvHRyAGsHRMveUVQdINghXIfF6xJDE';

  const viewer = new Cesium.Viewer('cesiumContainer', {
    terrainProvider: await Cesium.createWorldTerrainAsync({
      requestWaterMask: true,
      requestVertexNormals: true,
    }),
  });

  /* 倾斜摄影 */
  const osgb = await Cesium.Cesium3DTileset.fromUrl('/Assets/data/osgb/tileset.json');
  viewer.scene.primitives.add(osgb);
  viewer.zoomTo(osgb);

  const di = await Cesium.Cesium3DTileset.fromUrl('/Assets/data/di/tileset.json');
  const sh = await Cesium.Cesium3DTileset.fromUrl('/Assets/data/sh/tileset.json');
  const a  = await Cesium.Cesium3DTileset.fromUrl('/Assets/data/a/tileset.json');
  const heightOffset = 135;

  di.modelMatrix = Cesium.Matrix4.fromTranslation(new Cesium.Cartesian3(0, 0, heightOffset));
  di.style = new Cesium.Cesium3DTileStyle({ color: "color('rgba(0,255,255,0.01)')" });
  sh.modelMatrix = Cesium.Matrix4.fromTranslation(new Cesium.Cartesian3(0, 0, heightOffset));
  sh.show = false;

  viewer.scene.primitives.add(di);
  viewer.scene.primitives.add(sh);
  viewer.scene.primitives.add(a);

  /* 点击模型切换 sh 显示 */
  viewer.screenSpaceEventHandler.setInputAction((event) => {
    sh.show = false;
    const pickedFeature = viewer.scene.pick(event.position);
    if (!Cesium.defined(pickedFeature)) return;
    try {
      if (pickedFeature._batchId === 0) sh.show = true;
    } catch {}
  }, Cesium.ScreenSpaceEventType.LEFT_CLICK);

  /* 抛物线 */
  const twoPoints = [118.22951002492071, 35.10534526147898, 116.391389, 39.905556];
  animatedParabola(twoPoints);

  function animatedParabola(twoPoints) {
    const start = [twoPoints[0], twoPoints[1], 0];
    const step = 80;
    const heightProportion = 0.125;
    const dLon = (twoPoints[2] - start[0]) / step;
    const dLat = (twoPoints[3] - start[1]) / step;
    const deltaLon = dLon * Math.abs(111000 * Math.cos(start[1]));
    const deltaLat = dLat * 111000;
    const end = [0, 0, 0];
    const heigh = Math.floor(step * Math.sqrt(deltaLon ** 2 + deltaLat ** 2) * heightProportion);
    const x2 = 10000 * Math.sqrt(dLon ** 2 + dLat ** 2);
    const a = heigh / (x2 * x2);
    const y = (x) => Math.floor(heigh - a * x * x);

    for (let i = 1; i <= step; i++) {
      end[0] = start[0] + dLon;
      end[1] = start[1] + dLat;
      const x = x2 * ((2 * i) / step - 1);
      end[2] = y(x);

      const positions = Cesium.Cartesian3.fromDegreesArrayHeights([...start, ...end]);

      viewer.entities.add({
        polyline: {
          positions,
          width: 4,
          material: new Cesium.PolylineOutlineMaterialProperty({
            color: Cesium.Color.GOLD,
            outlineWidth: 0.3,
          }),
        },
      });

      start[0] = end[0];
      start[1] = end[1];
      start[2] = end[2];
    }
    viewer.clock.shouldAnimate = true;
    viewer.clock.multiplier = 1600;
  }

  /* 红点 canvas */
  function createScaledRedDot() {
    const canvas = document.createElement('canvas');
    canvas.width = 16;
    canvas.height = 16;
    const ctx = canvas.getContext('2d');
    ctx.beginPath();
    ctx.arc(8, 8, 6, 0, 2 * Math.PI);
    ctx.fillStyle = 'red';
    ctx.fill();
    ctx.strokeStyle = 'white';
    ctx.lineWidth = 0.3;
    ctx.stroke();
    return canvas;
  }

  /* 红点配置 */
  const redPoints = [ 
    { lon: 118.22840000032071, lat: 35.10694586947898, url: 'http://192.168.2.6:3001  ' },//pic1
    { lon: 118.22810000032071, lat: 35.10656486947898, url: 'http://192.168.2.6:3096  ' },//pic96
    { lon: 118.22770600000000, lat: 35.10656486947898, url: 'http://192.168.2.6:3002  ' },//pic2
    { lon: 118.22731100000000, lat: 35.10656486947898, url: 'http://192.168.2.6:3003  ' },//pic3
    { lon: 118.22693300000000, lat: 35.10656486947898, url: 'http://192.168.2.6:3097  ' },//pic4
    { lon: 118.22655500000000, lat: 35.10656486947898, url: 'http://192.168.2.6:3004 ' },//pic97
    { lon: 118.22655500000000, lat: 35.10632486947898, url: 'http://192.168.2.6:3005  ' },//pic5
    { lon: 118.22655500000000, lat: 35.10604486947898, url: 'http://192.168.2.6:3006 ' },//pic98
    { lon: 118.22693300000000, lat: 35.10604486947898, url: 'http://192.168.2.6:3098  ' },//pic6
    { lon: 118.22731100000000, lat: 35.10604486947898, url: 'http://192.168.2.6:3007  ' },//pic7
    { lon: 118.22770600000000, lat: 35.10604486947898, url: 'http://192.168.2.6:3099  ' },//pic8
    { lon: 118.22810000032071, lat: 35.10604486947898, url: 'http://192.168.2.6:3008 ' },//pic99
    { lon: 118.22810000032071, lat: 35.10632486947898, url: 'http://192.168.2.6:3009  ' },//pic9
    { lon: 118.22810000032071, lat: 35.10569999999999, url: 'http://192.168.2.6:3010 ' },//pic100
    { lon: 118.22770600000000, lat: 35.10569999999999, url: 'http://192.168.2.6:3011  ' },//pic10
    { lon: 118.22731100000000, lat: 35.10569999999999, url: 'http://192.168.2.6:3011  ' },//pic11
    { lon: 118.22693300000000, lat: 35.10569999999999, url: 'http://192.168.2.6:3012  ' },//pic12
    { lon: 118.22655500000000, lat: 35.10569999999999, url: 'http://192.168.2.6:3012 ' },//pic101
    { lon: 118.22655500000000, lat: 35.10544526147898, url: 'http://192.168.2.6:3013  ' },//pic13
    { lon: 118.22655500000000, lat: 35.10516526147898, url: 'http://192.168.2.6:3014 ' },//pic102
    { lon: 118.22693300000000, lat: 35.10516526147898, url: 'http://192.168.2.6:3015  ' },//pic14
    { lon: 118.22731100000000, lat: 35.10516526147898, url: 'http://192.168.2.6:3015  ' },//pic15
    { lon: 118.22770600000000, lat: 35.10516526147898, url: 'http://192.168.2.6:3016  ' },//pic16
    { lon: 118.22810000032071, lat: 35.10516526147898, url: 'http://192.168.2.9:3016 ' },//pic103
    { lon: 118.22810000032071, lat: 35.10544526147898, url: 'http://192.168.2.9:3017  ' },//pic17
    { lon: 118.22810000032071, lat: 35.10483526147898, url: 'http://192.168.2.9:3018 ' },//pic104
    { lon: 118.22770600000000, lat: 35.10483526147898, url: 'http://192.168.2.9:3019  ' },//pic18
    { lon: 118.22731100000000, lat: 35.10483526147898, url: 'http://192.168.2.9:3019  ' },//pic19
    { lon: 118.22693300000000, lat: 35.10483526147898, url: 'http://192.168.2.9:3020  ' },//pic20
    { lon: 118.22655500000000, lat: 35.10483526147898, url: 'http://192.168.2.9:3020 ' },//pic105
    { lon: 118.22655500000000, lat: 35.10455526147898, url: 'http://192.168.2.9:3021  ' },//pic21
    { lon: 118.22655500000000, lat: 35.10427526147898, url: 'http://192.168.2.9:3022 ' },//pic106
    { lon: 118.22693300000000, lat: 35.10427526147898, url: 'http://192.168.2.9:3023  ' },//pic22
    { lon: 118.22731100000000, lat: 35.10427526147898, url: 'http://192.168.2.9:3023  ' },//pic23
    { lon: 118.22770600000000, lat: 35.10427526147898, url: 'http://192.168.2.9:3024  ' },//pic24
    { lon: 118.22810000032071, lat: 35.10427526147898, url: 'http://192.168.2.9:3024 ' },//pic107 
    { lon: 118.22810000032071, lat: 35.10455526147898, url: 'http://192.168.2.9:3025  ' },//pic25
    { lon: 118.22810000032071, lat: 35.10394526147898, url: 'http://192.168.2.9:3026 ' },//pic108
    { lon: 118.22770600000000, lat: 35.10394526147898, url: 'http://192.168.2.9:3027  ' },//pic26
    { lon: 118.22731100000000, lat: 35.10394526147898, url: 'http://192.168.2.9:3027  ' },//pic27
    { lon: 118.22693300000000, lat: 35.10394526147898, url: 'http://192.168.2.9:3028  ' },//pic28
    { lon: 118.22655500000000, lat: 35.10394526147898, url: 'http://192.168.2.9:3028 ' },//pic109
    { lon: 118.22655500000000, lat: 35.10366526147898, url: 'http://192.168.2.9:3029  ' },//pic29
    { lon: 118.22655500000000, lat: 35.10338526147898, url: 'http://192.168.2.9:3030 ' },//pic110
    { lon: 118.22693300000000, lat: 35.10338526147898, url: 'http://192.168.2.9:3031  ' },//pic30
    { lon: 118.22731100000000, lat: 35.10338526147898, url: 'http://192.168.2.9:3031  ' },//pic31
    { lon: 118.22770600000000, lat: 35.10338526147898, url: 'http://192.168.2.9:3032  ' },//pic32
    { lon: 118.22810000032071, lat: 35.10338526147898, url: 'http://192.168.2.9:3032 ' },//pic111
    { lon: 118.22810000032071, lat: 35.10366526147898, url: 'http://192.168.2.9:3033  ' },//pic33
    { lon: 118.23060000032071, lat: 35.10656476947898, url: 'http://192.168.2.9:3034 ' },//pic112
    { lon: 118.23012500000000, lat: 35.10656476947898, url: 'http://192.168.2.9:3035  ' },//pic34
    { lon: 118.22965000032071, lat: 35.10656476947898, url: 'http://192.168.2.9:3035  ' },//pic35
    { lon: 118.22915000000000, lat: 35.10656476947898, url: 'http://192.168.2.9:3036  ' },//pic36
    { lon: 118.22865000032071, lat: 35.10656476947898, url: 'http://192.168.2.9:3036 ' },//pic113
    { lon: 118.22865000032071, lat: 35.10632486947898, url: 'http://192.168.2.9:3037  ' },//pic37
    { lon: 118.22865000032071, lat: 35.10604486947898, url: 'http://192.168.2.9:3038 ' },//pic114
    { lon: 118.22915000000000, lat: 35.10604486947898, url: 'http://192.168.2.9:3039  ' },//pic38
    { lon: 118.22965000032071, lat: 35.10604486947898, url: 'http://192.168.2.9:3039  ' },//pic39
    { lon: 118.23012500000000, lat: 35.10604486947898, url: 'http://192.168.2.9:3040  ' },//pic40
    { lon: 118.23060000032071, lat: 35.10604486947898, url: 'http://192.168.2.9:3040 ' },//pic115
    { lon: 118.23060000032071, lat: 35.10632486947898, url: 'http://192.168.2.9:3041  ' },//pic41
    { lon: 118.23060000032071, lat: 35.10569999999999, url: 'http://192.168.2.9:3042 ' },//pic116
    { lon: 118.23012500000000, lat: 35.10569999999999, url: 'http://192.168.2.9:3043  ' },//pic42
    { lon: 118.22965000032071, lat: 35.10569999999999, url: 'http://192.168.2.9:3043  ' },//pic43
    { lon: 118.22915000000000, lat: 35.10569999999999, url: 'http://192.168.2.9:3044  ' },//pic44
    { lon: 118.22865000032071, lat: 35.10569999999999, url: 'http://192.168.2.9:3044 ' },//pic117
    { lon: 118.22865000032071, lat: 35.10544526147898, url: 'http://192.168.2.9:3045  ' },//pic45
    { lon: 118.22865000032071, lat: 35.10516526147898, url: 'http://192.168.2.9:3046 ' },//pic118
    { lon: 118.22915000000000, lat: 35.10516526147898, url: 'http://192.168.2.9:3047  ' },//pic46
    { lon: 118.22965000032071, lat: 35.10516526147898, url: 'http://192.168.2.9:3047  ' },//pic47
    { lon: 118.23012500000000, lat: 35.10516526147898, url: 'http://192.168.2.9:3048  ' },//pic48
    { lon: 118.23060000032071, lat: 35.10516526147898, url: 'http://192.168.2.9:3048 ' },//pic119
    { lon: 118.23060000032071, lat: 35.10544526147898, url: 'http://192.168.2.9:3049  ' },//pic49
    { lon: 118.23060000032071, lat: 35.10483526147898, url: 'http://192.168.2.9:3050 ' },//pic120
    { lon: 118.23012500000000, lat: 35.10483526147898, url: 'http://192.168.2.9:3051  ' },//pic50
    { lon: 118.22965000032071, lat: 35.10483526147898, url: 'http://192.168.2.9:3051  ' },//pic51
    { lon: 118.22915000000000, lat: 35.10483526147898, url: 'http://192.168.2.9:3052  ' },//pic52
    { lon: 118.22865000032071, lat: 35.10483526147898, url: 'http://192.168.2.9:3052 ' },//pic121
    { lon: 118.22865000032071, lat: 35.10455526147898, url: 'http://192.168.2.9:3053  ' },//pic53
    { lon: 118.22865000032071, lat: 35.10427526147898, url: 'http://192.168.2.9:3054 ' },//pic122
    { lon: 118.22915000000000, lat: 35.10427526147898, url: 'http://192.168.2.9:3055  ' },//pic54
    { lon: 118.22965000032071, lat: 35.10427526147898, url: 'http://192.168.2.9:3055  ' },//pic55
    { lon: 118.23012500000000, lat: 35.10427526147898, url: 'http://192.168.2.9:3055  ' },//pic56
    { lon: 118.23060000032071, lat: 35.10427526147898, url: 'http://192.168.2.9:3056 ' },//pic123
    { lon: 118.23060000032071, lat: 35.10455526147898, url: 'http://192.168.2.9:3057  ' },//pic57
    { lon: 118.23010000032071, lat: 35.10394526147898, url: 'http://192.168.2.9:3058 ' },//pic124
    { lon: 118.22972500000000, lat: 35.10394526147898, url: 'http://192.168.2.9:3059 ' },//pic58
    { lon: 118.22935000032071, lat: 35.10394526147898, url: 'http://192.168.2.9:3059  ' },//pic59
    { lon: 118.22900000000000, lat: 35.10394526147898, url: 'http://192.168.2.9:3060 ' },//pic60
    { lon: 118.22865000032071, lat: 35.10394526147898, url: 'http://192.168.2.9:3060 ' },//pic125
    { lon: 118.22865000032071, lat: 35.10366526147898, url: 'http://192.168.2.9:3061  ' },//pic61
    { lon: 118.22865000032071, lat: 35.10338526147898, url: 'http://192.168.2.9:3062 ' },//pic126
    { lon: 118.22900000000000, lat: 35.10338526147898, url: 'http://192.168.2.9:3063 ' },//pic62
    { lon: 118.22935000032071, lat: 35.10338526147898, url: 'http://192.168.2.9:3063  ' },//pic63
    { lon: 118.22972500000000, lat: 35.10338526147898, url: 'http://192.168.2.9:3064 ' },//pic64
    { lon: 118.23010000032071, lat: 35.10338526147898, url: 'http://192.168.2.9:3064 ' },//pic127
    { lon: 118.23010000032071, lat: 35.10366526147898, url: 'http://192.168.2.9:3065  ' },//pic65
    { lon: 118.22770000000000, lat: 35.10308526147898, url: 'http://192.168.2.9:3066 ' },//pic66
    { lon: 118.22647999999999, lat: 35.10308526147898, url: 'http://192.168.2.9:3067  ' },//pic67
    { lon: 118.22647999999999, lat: 35.10277526147898, url: 'http://192.168.2.9:3068 ' },//pic68
    { lon: 118.22647999999999, lat: 35.10249526147898, url: 'http://192.168.2.9:3069  ' },//pic69
    { lon: 118.22770000000000, lat: 35.10249526147898, url: 'http://192.168.2.9:3070 ' },//pic70
    { lon: 118.22770000000000, lat: 35.10277526147898, url: 'http://192.168.2.9:3071  ' },//pic71
    { lon: 118.22770000000000, lat: 35.10217526147898, url: 'http://192.168.2.9:3072 ' },//pic72
    { lon: 118.22647999999999, lat: 35.10217526147898, url: 'http://192.168.2.9:3073  ' },//pic73
    { lon: 118.22647999999999, lat: 35.10189526147898, url: 'http://192.168.2.9:3074 ' },//pic74   
    { lon: 118.22647999999999, lat: 35.10161526147898, url: 'http://192.168.2.9:3075  ' },//pic75
    { lon: 118.22647999999999, lat: 35.10133526147898, url: 'http://192.168.2.9:3076 ' },//pic76
    { lon: 118.22770000000000, lat: 35.10133526147898, url: 'http://192.168.2.9:3077  ' },//pic77
    { lon: 118.22770000000000, lat: 35.10161526147898, url: 'http://192.168.2.9:3078 ' },//pic78 
    { lon: 118.22770000000000, lat: 35.10189526147898, url: 'http://192.168.2.9:3079  ' },//pic79
    { lon: 118.22900000000000, lat: 35.10217526147898, url: 'http://192.168.2.9:3080 ' },//pic80
    { lon: 118.22810000032071, lat: 35.10217526147898, url: 'http://192.168.2.9:3081  ' },//pic81
    { lon: 118.22810000032071, lat: 35.10189526147898, url: 'http://192.168.2.9:3082 ' },//pic82
    { lon: 118.22810000032071, lat: 35.10161526147898, url: 'http://192.168.2.9:3083  ' },//pic83
    { lon: 118.22810000032071, lat: 35.10133526147898, url: 'http://192.168.2.9:3084 ' },//pic84
    { lon: 118.22900000000000, lat: 35.10133526147898, url: 'http://192.168.2.9:3085  ' },//pic85
    { lon: 118.22900000000000, lat: 35.10161526147898, url: 'http://192.168.2.9:3086  ' },//pic86
    { lon: 118.22900000000000, lat: 35.10189526147898, url: 'http://192.168.2.9:3087  ' },//pic87
    { lon: 118.22935000032071, lat: 35.10308526147898, url: 'http://192.168.2.9:3088  ' },//pic88
    { lon: 118.22865000032071, lat: 35.10308526147898, url: 'http://192.168.2.9:3089  ' },//pic89
    { lon: 118.22810000032071, lat: 35.10308526147898, url: 'http://192.168.2.9:3090  ' },//pic90
    { lon: 118.22810000032071, lat: 35.10277526147898, url: 'http://192.168.2.9:3091  ' },//pic91
    { lon: 118.22810000032071, lat: 35.10249526147898, url: 'http://192.168.2.9:3092  ' },//pic92
    { lon: 118.22865000032071, lat: 35.10249526147898, url: 'http://192.168.2.9:3093  ' },//pic93
    { lon: 118.22935000032071, lat: 35.10249526147898, url: 'http://192.168.2.9:3094  ' },//pic94
    { lon: 118.22935000032071, lat: 35.10277526147898, url: 'http://192.168.2.9:3095  ' },//pic95

/* 你的原始数组，太长省略，保持不动 */];
  const redEntities = []; // 保存引用方便后续查找

  redPoints.forEach((pt) => {
    const entity = viewer.entities.add({
      position: Cesium.Cartesian3.fromDegrees(pt.lon, pt.lat, 50),
      billboard: {
        image: createScaledRedDot(),
        scaleByDistance: new Cesium.NearFarScalar(1, 1, 8000, 0.4),
        width: 32,
        height: 32,
        verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
        heightReference: Cesium.HeightReference.RELATIVE_TO_GROUND,
        disableDepthTestDistance: Number.POSITIVE_INFINITY,
        show: false, // 初始隐藏
      },
    });
    entity.url = pt.url;
    entity.lon = pt.lon;
    entity.lat = pt.lat;
    redEntities.push(entity);
  });

  /* 鼠标移动事件：靠近才显示 */
  const mouseMoveHandler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas);
  mouseMoveHandler.setInputAction((movement) => {
    const mousePosition = viewer.scene.pickPosition(movement.endPosition);
    if (!mousePosition) return;

    redEntities.forEach((entity) => {
      const pointPosition = Cesium.Cartesian3.fromDegrees(entity.lon, entity.lat, 50);
      const distance = Cesium.Cartesian3.distance(mousePosition, pointPosition);
      entity.billboard.show = distance < 50; // 50 米内显示
    });
  }, Cesium.ScreenSpaceEventType.MOUSE_MOVE);

  /* 点击跳转 */
  viewer.screenSpaceEventHandler.setInputAction((event) => {
    const pickedObject = viewer.scene.pick(event.position);
    if (Cesium.defined(pickedObject) && pickedObject.id && pickedObject.id.url) {
      window.open(pickedObject.id.url, '_blank');
    }
  }, Cesium.ScreenSpaceEventType.LEFT_CLICK);
});
</script>

<style>
* {
  box-sizing: border-box;
  padding: 0;
  margin: 0;
}
#app {
  margin: 0;
  padding: 0;
}
#cesiumContainer {
  width: 100vw;
  height: 100vh;
}
</style>