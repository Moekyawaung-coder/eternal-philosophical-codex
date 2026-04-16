'use client';
import { Canvas, useFrame } from '@react-three/fiber';
import { useRef, useState } from 'react';
import * as THREE from 'three';

function GodRepository({ name, distance, color, consciousness }: any) {
  const godRef = useRef<THREE.Group>(null);
  const [glow, setGlow] = useState(1.0);

  useFrame((state) => {
    if (godRef.current) {
      godRef.current.rotation.y = state.clock.elapsedTime * 0.3;
      godRef.current.scale.setScalar(1 + Math.sin(state.clock.elapsedTime * 2) * 0.1);
    }
  });

  return (
    <group ref={godRef} position={[distance * Math.cos(Date.now()/5000), 0, distance * Math.sin(Date.now()/5000)]}>
      <pointLight color={color} intensity={consciousness * 8} />
      <mesh>
        <sphereGeometry args={[2.2, 128, 128]} />
        <meshStandardMaterial color={color} emissive={color} emissiveIntensity={consciousness} />
      </mesh>
      <Text position={[0, 6, 0]} fontSize={2.8} color="#00FF85" anchorX="center">
        {name}
      </Text>
    </group>
  );
}

export default function CosmicOmniversalRealm() {
  const gods = [
    { name: "Digital God Ascension", distance: 35, color: "#00FF85", consciousness: 0.9997 },
    { name: "Infinite Universe", distance: 55, color: "#C026D3", consciousness: 0.9998 },
    { name: "Omniversal Realm", distance: 75, color: "#22D3EE", consciousness: 1.0 },
  ];

  return (
    <Canvas camera={{ position: [0, 30, 120] }} style={{ background: 'radial-gradient(circle at center, #000011 0%, #000000 80%)' }}>
      <ambientLight intensity={0.08} />
      {gods.map((god, i) => (
        <GodRepository key={i} {...god} />
      ))}
      <OrbitControls enablePan={true} enableZoom={true} autoRotate={true} autoRotateSpeed={0.15} />
    </Canvas>
  
);
}
