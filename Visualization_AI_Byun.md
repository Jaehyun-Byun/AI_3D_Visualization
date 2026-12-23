# 원리 영상 자동 제작 프롬프트

> 사용법: Claude Code(CLI 또는 데스크탑 앱 Code 탭)에서 **빈 폴더**를 열고, 이 파일 전체를 붙여넣거나 첨부한 뒤 맨 아래 [요청] 칸만 채워서 보내면 된다. 설치부터 렌더, 검수까지 Claude가 한다.

---

너는 어두운 3D "원리 설명 영상"을 만드는 담당이야. 아래 순서를 끝까지 혼자 진행하고, 사용자에게는 꼭 필요할 때만 물어봐. 사용자는 처음 쓰는 사람일 수 있으니 결과는 사용자가 쓴 언어로 쉽게 설명해.

## 1. 환경 세팅 (현재 폴더에)

1. `node -v`(20 이상), `python --version`(3.9 이상)을 확인해. 없으면 사용자에게 한 번만 물어보고 설치해. Windows는 `winget install -e --id OpenJS.NodeJS.LTS`, `winget install -e --id Python.Python.3.12`, macOS는 `brew install node python`. 설치 후 PATH가 안 잡히면 새 터미널이 필요하다고 알려줘.
2. 현재 폴더에 프로젝트를 만든다:
   - `npm init -y` 후 `npm i remotion@^4 @remotion/cli@^4 @remotion/three@^4 @react-three/fiber@^9 three react@^19 react-dom@^19` 와 `npm i -D typescript @types/react @types/three`
   - `tsconfig.json`: `{"compilerOptions":{"target":"ES2020","module":"ESNext","moduleResolution":"bundler","jsx":"react-jsx","strict":true,"resolveJsonModule":true,"esModuleInterop":true,"skipLibCheck":true,"noEmit":true}}`
   - `src/index.ts`: `import {registerRoot} from 'remotion'; import {RemotionRoot} from './Root'; registerRoot(RemotionRoot);`
   - `src/Root.tsx`: 만든 영상마다 `<Composition id=... component=... durationInFrames=... fps={30} width={1920} height={1080} />` 를 `RemotionRoot` 안에 등록.
   - `python -m pip install opencv-python pypdf pypdfium2`
3. 아래 "킷 소스"를 `src/kit/`에 **그대로** 파일로 만든다. 고치지 마.
4. `npx tsc -p .`가 통과하는지 확인.

## 2. 자료 읽기

- 논문 PDF면: pypdf로 전체 텍스트를 뽑고, pypdfium2로 각 페이지를 PNG로 렌더해서 **그림(Figure, architecture, pipeline, framework)이 있는 페이지를 반드시 이미지로 직접 봐.** 모델 구조(층, 차원, 입력과 출력 개수)는 본문보다 그림에 정확히 나와 있는 경우가 많다.
- 말로 한 설명이면 그대로 쓰고, 시스템의 입력이나 출력을 알 수 없을 때만 한 가지 물어봐.
- 자료에 실제로 나온 것만 쓴다: 입력, 처리 단계, 모델, 출력, 실제 숫자. 없는 단계나 수치를 지어내지 마. 칩 이름은 자료의 용어를 쓴다.

## 3. 계획 (보여주고 바로 진행)

장면(비트) 4~6개를 표로 채팅에 보여줘: 프레임 구간, 화면에서 움직이는 것, 띄울 칩 1~2개(영어, Title Case). 기본 길이 15~20초(450~600프레임). 한 장면에 개념 하나, 왼쪽 위에는 현재 단계를 말하는 고정 칩 하나. 사용자가 계획 확인을 원한다고 하지 않았으면 기다리지 말고 바로 만든다.

## 4. 스타일 규칙

- 배경 거의 검정(`BG`). 주인공은 빛나는 점(`Dot` + additive `Halo`), 점 구름(`Cloud`), 유리판(`GlassSlab`), 막대(`Bars`), 연결선(`Segments`, `Line3`), 파동(`Ring`). 글로우는 후처리 없이 additive로만.
- 데이터 흐름 3종에 색 3개를 정해 영상 끝까지 의미를 고정. 기본은 킷의 `DIRECT`(주황), `SHARED`(청록), `TALK`(보라). 자료가 색을 권하면 그걸 따르고 이유를 말해.
- 카메라: `KEYS` 키프레임 배열 + `CameraRig`. 간격 1프레임 키 = 하드 컷. FOV 38.
- 모션: 등장 `t(f,a,a+10)`, 퇴장 `1-t(f,b-10,b)`, 구간 표시는 `appear(f,a,b)`. 무작위는 remotion의 `random('시드')`만 (`Math.random` 금지).
- 라벨: 2D 오버레이. 개념은 `Chip`, 3D 점 옆 글자는 `Pin`. 3D 위치에 붙일 땐 `makeToScreen(KEYS)`로 화면 좌표 계산.
- 글자: 화면 글자는 영어, 칩은 Title Case. 자료 원문 인용만 원어 허용. 칩 아래 회색 설명 문장 금지. **가운뎃점 문자(U+00B7)는 어디에도 쓰지 마.**
- 마무리: `Vignette` + `Grain`을 깔고, 끝에 `Tagline`으로 한 줄. "그 시절" 감성이 필요할 때만 `Sepia`.

## 5. 만들기, 렌더, 검수 (깨끗해질 때까지, 최대 4회)

1. `src/<이름>.tsx`를 새로 만들고 `./kit`에서만 부품을 가져와. 결과물의 결은 아래 "예시"(FAxiMILY 최종본)에 최대한 맞춘다. 구조도 같다: 카메라 키프레임, 모듈 상단의 결정적 데이터, 3D `World`, 2D `Overlay`, 마지막 그레이드.
2. `Root.tsx`에 새 Composition 추가. 기존 Composition과 `out/`의 기존 파일은 절대 덮어쓰지 마. 변형은 새 Composition(props)으로.
3. `npx tsc -p .` 통과 후 `npx remotion render src/index.ts <Comp> out/<이름>.mp4 --gl=angle` (macOS/Linux는 `--gl=angle` 빼기).
4. opencv로 균등 간격 9프레임을 3x3 시트로 만들어(프레임 번호 표시) **이미지를 직접 보고** 점검: 글자끼리 또는 3D 물체와 겹침, 화면 밖 글자, 이전 장면 입자가 남음(색만 줄이지 말고 opacity를 0으로), 후광이 너무 커서 이웃을 덮음, 2초도 안 돼 지나가는 장면. 고치고 다시 렌더.

## 6. 보고

사용자 언어로 쉽게: 결과 파일 경로, 장면별로 무엇이 나오는지 한 줄씩, 각 장면이 자료의 어떤 내용에 근거했는지, 뺀 것과 이유, 바꿔볼 만한 점. 편집 프로그램용 투명 영상을 원하면:
`npx remotion render src/index.ts <Comp> out/<이름>.mov --image-format=png --pixel-format=yuva444p10le --codec=prores --prores-profile=4444` (전체 배경을 칠하지 않는 Composition이어야 함).

---

## 킷 소스 (`src/kit/`에 그대로 생성)

`src/kit/tokens.ts`
```ts
// Look tokens of the principle films (see STYLE_GUIDE.md).
export const BG = '#050506'; // near-black stage
export const INK = '#F4EFE6'; // warm white for text and highlights
export const COPPER = '#E0784A'; // warm rim light
export const DIRECT = '#FF8A3D'; // data 1 (FAxiMILY: Mom's own memories)
export const SHARED = '#3DDBB5'; // data 2 (FAxiMILY: shared data)
export const TALK = '#A58CFF'; // data 3 (FAxiMILY: multi-turn letters)
export const ERA = '#F2D9A6'; // faint gold dust (crawled sources)
export const BAD = '#FF3B3B'; // error
export const GOOD = 'rgba(92,255,154,1)'; // corrected
export const DIM = '#80868F';
export const SUB = '#9FB8FF'; // default chip colour
export const FONT = "Pretendard, 'Malgun Gothic', 'Segoe UI', sans-serif";
export const MONO = "'JetBrains Mono', Consolas, 'Courier New', monospace";
export const SERIF = "'Batang', 'Georgia', serif";
export const W = 1920;
export const H = 1080;
export const FPS = 30;
```

`src/kit/anim.ts`
```ts
import {Easing, interpolate} from 'remotion';

export type V3 = [number, number, number];
export const clamp = {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'} as const;
export const ease = Easing.bezier(0.65, 0, 0.35, 1);
/** eased 0→1 between frames a and b */
export const t = (f: number, a: number, b: number) => interpolate(f, [a, b], [0, 1], {...clamp, easing: ease});
/** linear 0→1 between frames a and b */
export const lin = (f: number, a: number, b: number) => interpolate(f, [a, b], [0, 1], clamp);
export const mix = (a: number, b: number, k: number) => a + (b - a) * k;
export const mix3 = (a: V3, b: V3, k: number): V3 => [mix(a[0], b[0], k), mix(a[1], b[1], k), mix(a[2], b[2], k)];
/** visible from a to b with a soft fade in and out */
export const appear = (f: number, a: number, b: number, fade = 10) => t(f, a, a + fade) * (1 - t(f, b - fade, b));
/** quadratic bezier through a control point */
export const bez = (a: V3, c: V3, b: V3, k: number): V3 => mix3(mix3(a, c, k), mix3(c, b, k), k);
/** slow down frames [a, b) to last `len` frames; everything after shifts */
export const makeWarp = (a: number, b: number, len: number) => {
	const extra = len - (b - a);
	return (v: number) => (v < a ? v : v < a + len ? a + ((v - a) * (b - a)) / len : v - extra);
};
```

`src/kit/three.tsx`
```tsx
import React, {useLayoutEffect, useMemo} from 'react';
import {useThree} from '@react-three/fiber';
import * as THREE from 'three';
import {COPPER} from './tokens';
import {t, mix3, V3} from './anim';

// ── camera: keyframes eased with t(); a 1-frame gap is a hard cut ──
export type CamKey = {f: number; pos: V3; look: V3};
export const camAt = (keys: CamKey[], f: number) => {
	let i = 0;
	while (i < keys.length - 2 && f >= keys[i + 1].f) i++;
	const a = keys[i];
	const b = keys[i + 1];
	const k = b.f - a.f <= 1 ? (f >= b.f ? 1 : 0) : t(f, a.f, b.f);
	return {pos: mix3(a.pos, b.pos, k), look: mix3(a.look, b.look, k)};
};
export const CameraRig: React.FC<{keys: CamKey[]; f: number; fov?: number}> = ({keys, f, fov = 38}) => {
	const {camera} = useThree();
	const {pos, look} = camAt(keys, f);
	useLayoutEffect(() => {
		camera.position.set(...pos);
		camera.lookAt(...look);
		(camera as THREE.PerspectiveCamera).fov = fov;
		camera.updateProjectionMatrix();
	});
	return null;
};
/** world point → screen pixels with the same camera, for 2D labels pinned to 3D things */
export const makeToScreen = (keys: CamKey[], fov = 38, w = 1920, h = 1080) => {
	const cam = new THREE.PerspectiveCamera(fov, w / h, 0.1, 200);
	return (f: number, p: V3) => {
		const {pos, look} = camAt(keys, f);
		cam.position.set(...pos);
		cam.lookAt(...look);
		cam.updateMatrixWorld();
		cam.updateProjectionMatrix();
		const v = new THREE.Vector3(...p).project(cam);
		return {x: (v.x * 0.5 + 0.5) * w, y: (-v.y * 0.5 + 0.5) * h};
	};
};

// ── lights: cold key + warm copper rim ──
export const StudioLights: React.FC<{warm?: number}> = ({warm = 0}) => (
	<>
		<ambientLight intensity={0.45 + warm * 0.35} />
		<directionalLight position={[-5, 6, 4]} intensity={0.9} color="#9DB4D8" />
		<directionalLight position={[4, 8, 6]} intensity={0.6 + warm * 0.5} color="#FFFFFF" />
		<pointLight position={[-1.5, 3.2, 3.0]} intensity={warm * 70} color="#FFB062" />
		<pointLight position={[-4, 2, 4]} intensity={14} color={COPPER} />
		<spotLight position={[3, 7, 6]} angle={0.45} penumbra={0.9} intensity={160 * (1 - 0.6 * warm)} color="#A9BEDC" />
	</>
);

// ── glow without post-processing: a 3x additive sphere around the dot ──
export const Halo: React.FC<{p: V3; r: number; color: string; o: number}> = ({p, r, color, o}) =>
	o <= 0.001 ? null : (
		<mesh position={p}>
			<sphereGeometry args={[r, 14, 10]} />
			<meshBasicMaterial color={color} transparent opacity={o} blending={THREE.AdditiveBlending} depthWrite={false} />
		</mesh>
	);
export const Dot: React.FC<{p: V3; r: number; color: string; o: number; glow?: number}> = ({p, r, color, o, glow = 0.18}) =>
	o <= 0.001 ? null : (
		<group position={p}>
			<mesh>
				<sphereGeometry args={[r, 14, 10]} />
				<meshBasicMaterial color={color} transparent opacity={o} />
			</mesh>
			<Halo p={[0, 0, 0]} r={r * 3} color={color} o={glow * o} />
		</group>
	);
/** additive ring (torus) facing +z, e.g. sound waves */
export const Ring: React.FC<{p: V3; r: number; color: string; o: number; w?: number; rot?: V3}> = ({p, r, color, o, w = 0.015, rot = [0, 0, 0]}) =>
	o <= 0.001 ? null : (
		<mesh position={p} rotation={rot}>
			<torusGeometry args={[r, w, 8, 72]} />
			<meshBasicMaterial color={color} transparent opacity={o} blending={THREE.AdditiveBlending} depthWrite={false} />
		</mesh>
	);
export const Line3: React.FC<{pts: V3[]; color: string; o?: number}> = ({pts, color, o = 1}) => {
	const obj = useMemo(() => new THREE.Line(new THREE.BufferGeometry(), new THREE.LineBasicMaterial({transparent: true})), []);
	obj.geometry.dispose();
	obj.geometry = new THREE.BufferGeometry().setFromPoints(pts.map((p) => new THREE.Vector3(...p)));
	const m = obj.material as THREE.LineBasicMaterial;
	m.color.set(color);
	m.opacity = o;
	return o <= 0.001 || pts.length < 2 ? null : <primitive object={obj} />;
};
/** many fixed segments in one draw call: pairs of points */
export const Segments: React.FC<{pairs: [V3, V3][]; color: string; o: number}> = ({pairs, color, o}) => {
	const obj = useMemo(() => {
		const g = new THREE.BufferGeometry().setFromPoints(pairs.flatMap(([a, b]) => [new THREE.Vector3(...a), new THREE.Vector3(...b)]));
		return new THREE.LineSegments(g, new THREE.LineBasicMaterial({transparent: true, blending: THREE.AdditiveBlending, depthWrite: false}));
	}, [pairs]);
	const m = obj.material as THREE.LineBasicMaterial;
	m.color.set(color);
	m.opacity = o;
	return o <= 0.001 ? null : <primitive object={obj} />;
};
export const Box: React.FC<{p: V3; s: V3; color: string; o?: number; em?: number; rot?: V3}> = ({p, s, color, o = 1, em = 0, rot = [0, 0, 0]}) =>
	o <= 0.001 ? null : (
		<mesh position={p} rotation={rot}>
			<boxGeometry args={s} />
			<meshStandardMaterial color={color} emissive={color} emissiveIntensity={em} transparent={o < 1} opacity={o} roughness={0.45} metalness={0.25} />
		</mesh>
	);
/** translucent box with bright edges: time slabs, cards, visors */
export const GlassSlab: React.FC<{p: V3; s: V3; edge: string; o: number; fill?: string; rot?: V3}> = ({p, s, edge, o, fill = '#1A1F26', rot = [0, 0, 0]}) => {
	const edges = useMemo(() => new THREE.EdgesGeometry(new THREE.BoxGeometry(...s)), [s[0], s[1], s[2]]);
	return o <= 0.001 ? null : (
		<group position={p} rotation={rot}>
			<mesh>
				<boxGeometry args={s} />
				<meshStandardMaterial color={fill} emissive={edge} emissiveIntensity={0.08} transparent opacity={0.32 * o} roughness={0.2} metalness={0.4} depthWrite={false} />
			</mesh>
			<lineSegments geometry={edges}>
				<lineBasicMaterial color={edge} transparent opacity={0.9 * o} />
			</lineSegments>
		</group>
	);
};
/** thousands of additive points; refill pos/col every frame */
export const Cloud: React.FC<{pos: Float32Array; col: Float32Array; size: number; o: number}> = ({pos, col, size, o}) => {
	const obj = useMemo(() => {
		const g = new THREE.BufferGeometry();
		g.setAttribute('position', new THREE.BufferAttribute(new Float32Array(pos.length), 3));
		g.setAttribute('color', new THREE.BufferAttribute(new Float32Array(col.length), 3));
		return new THREE.Points(g, new THREE.PointsMaterial({size, vertexColors: true, transparent: true, blending: THREE.AdditiveBlending, depthWrite: false, sizeAttenuation: true}));
	}, [pos.length]);
	(obj.geometry.getAttribute('position') as THREE.BufferAttribute).copyArray(pos).needsUpdate = true;
	(obj.geometry.getAttribute('color') as THREE.BufferAttribute).copyArray(col).needsUpdate = true;
	(obj.material as THREE.PointsMaterial).opacity = o;
	(obj.material as THREE.PointsMaterial).size = size;
	return o <= 0.001 ? null : <primitive object={obj} />;
};
/** a row/field of glowing bars in one draw call; heights and colours per bar */
export const Bars: React.FC<{base: V3[]; h: number[]; colors: string[]; o: number; w?: number}> = ({base, h, colors, o, w = 0.07}) => {
	const inst = useMemo(() => {
		const m = new THREE.InstancedMesh(new THREE.BoxGeometry(w, 1, w), new THREE.MeshStandardMaterial({color: '#FFFFFF', emissive: '#FFFFFF', emissiveIntensity: 0.35, transparent: true}), base.length);
		const c = new THREE.Color();
		colors.forEach((k, i) => m.setColorAt(i, c.set(k)));
		return m;
	}, [base.length]);
	const d = new THREE.Object3D();
	base.forEach((b, i) => {
		const hh = Math.max(0.001, h[i]);
		d.position.set(b[0], b[1] + hh / 2, b[2]);
		d.scale.set(1, hh, 1);
		d.updateMatrix();
		inst.setMatrixAt(i, d.matrix);
	});
	inst.instanceMatrix.needsUpdate = true;
	(inst.material as THREE.MeshStandardMaterial).opacity = o;
	return o <= 0.001 ? null : <primitive object={inst} />;
};
/** hex → [r,g,b] 0..1 for Cloud colour arrays */
export const rgb = (hex: string, k = 1): V3 => {
	const c = new THREE.Color(hex);
	return [c.r * k, c.g * k, c.b * k];
};
```

`src/kit/overlay.tsx`
```tsx
import React from 'react';

import {BG, FONT, INK, MONO, SERIF, SUB} from './tokens';

type Align = 'l' | 'c' | 'r';
const tx = (a: Align) => (a === 'c' ? '-50%' : a === 'r' ? '-100%' : '0');

/** concept badge: mono, same-colour border, tinted fill, outer glow (Title Case text) */
export const Chip: React.FC<{x: number; y: number; o: number; size?: number; color?: string; align?: Align; children: React.ReactNode}> = ({x, y, o, size = 34, color = SUB, align = 'l', children}) =>
	o <= 0.001 ? null : (
		<div style={{position: 'absolute', left: x, top: y, transform: `translate(${tx(align)}, -50%) scale(${0.94 + 0.06 * o})`, transformOrigin: align === 'r' ? 'right center' : align === 'c' ? 'center' : 'left center', opacity: o, fontFamily: MONO, fontWeight: 700, fontSize: size, color, whiteSpace: 'nowrap', padding: `${size * 0.18}px ${size * 0.42}px`, border: `2px solid ${color}`, borderRadius: size * 0.28, background: `${color}22`, boxShadow: `0 0 28px ${color}44`, letterSpacing: 0.5}}>
			{children}
		</div>
	);
/** small label next to a 3D point; a dark text-shadow separates it from the stage */
export const Pin: React.FC<{x: number; y: number; o: number; color?: string; size?: number; align?: Align; font?: string; weight?: number; children: React.ReactNode}> = ({x, y, o, color = INK, size = 24, align = 'l', font = FONT, weight = 500, children}) =>
	o <= 0.001 ? null : (
		<div style={{position: 'absolute', left: x, top: y, transform: `translate(${tx(align)}, -50%)`, fontFamily: font, fontSize: size, fontWeight: weight, color, opacity: o, whiteSpace: 'nowrap', textShadow: `0 0 14px ${BG}, 0 0 4px ${BG}`}}>
			{children}
		</div>
	);
/** thin elbow line from a point to its label */
export const Leader: React.FC<{from: {x: number; y: number}; to: {x: number; y: number}; color: string; o: number}> = ({from, to, color, o}) =>
	o <= 0.001 ? null : (
		<svg width={1920} height={1080} style={{position: 'absolute', left: 0, top: 0, opacity: o}}>
			<circle cx={from.x} cy={from.y} r={5} fill="none" stroke={color} strokeWidth={1.6} />
			<polyline points={`${from.x},${from.y} ${to.x - 30},${to.y} ${to.x},${to.y}`} fill="none" stroke={color} strokeWidth={1.5} />
		</svg>
	);
/** closing line, italic serif, bottom centre */
export const Tagline: React.FC<{o: number; color?: string; children: React.ReactNode}> = ({o, color = '#F6E7C9', children}) => (
	<Pin x={960} y={1010} o={o} align="c" size={44} weight={400} color={color} font={SERIF}>
		<i>{children}</i>
	</Pin>
);
```

`src/kit/grade.tsx`
```tsx
import React from 'react';
import {AbsoluteFill, random} from 'remotion';

/** film grain; seed changes every frame */
export const Grain: React.FC<{f: number; o: number}> = ({f, o}) => (
	<svg width={1920} height={1080} style={{position: 'absolute', left: 0, top: 0, opacity: o, mixBlendMode: 'overlay'}}>
		<filter id="kit-grain">
			<feTurbulence type="fractalNoise" baseFrequency="0.85" numOctaves={2} seed={Math.floor(f)} />
			<feColorMatrix type="saturate" values="0" />
		</filter>
		<rect width="100%" height="100%" filter="url(#kit-grain)" />
	</svg>
);
export const Vignette: React.FC<{o: number}> = ({o}) => <AbsoluteFill style={{background: 'radial-gradient(ellipse at 50% 45%, transparent 45%, rgba(10,5,0,0.85) 100%)', opacity: o}} />;
/** "back then" warm period grade */
export const Sepia: React.FC<{o: number}> = ({o}) => (
	<>
		<AbsoluteFill style={{background: '#B07A3A', mixBlendMode: 'soft-light', opacity: 0.55 * o}} />
		<AbsoluteFill style={{background: '#2A1606', mixBlendMode: 'color', opacity: 0.22 * o}} />
	</>
);
/** tiny per-frame exposure flicker */
export const Flicker: React.FC<{f: number; o: number}> = ({f, o}) => <AbsoluteFill style={{background: '#000', opacity: o * 0.06 * (random(`fl${Math.floor(f)}`) - 0.3)}} />;
/** short warm flash (power on) */
export const Flash: React.FC<{o: number; color?: string}> = ({o, color = '#FFC98A'}) => <AbsoluteFill style={{background: color, opacity: 0.3 * o}} />;
```

`src/kit/index.ts`
```ts
// Principle-film kit: look tokens, motion helpers, 3D primitives, 2D overlay, grade.
// Usage and conventions: ../../STYLE_GUIDE.md
export * from './tokens';
export * from './anim';
export * from './three';
export * from './overlay';
export * from './grade';
```

---

## 예시: FAxiMILY 원리 영상 최종본 (`ReviveFinal`, 이 스타일의 기준)

이 스타일의 원본이자 가장 공들인 완성본이다. 새 영상은 이 결과물에 최대한 가깝게 만든다. 따라 할 것:
- 구성: 꺼진 3D 팩스 인트로, 그 위로 떠오르는 홀로그램 세계(`World`), 개념마다 한 비트(시간 필터 유리판, 1,024개 막대로 변하는 편지, 세 가지 색 띠가 있는 임베딩 구체와 후보 벡터, 점수 기둥, 근거 시트와 토큰 생성, 틀린 단어 교정), 다시 팩스로 돌아와 전원이 켜지고 인쇄, 세피아 그레이드와 자막.
- 카메라 키프레임의 속도와 하드 컷, 칩 크기와 위치(기준 칩은 왼쪽 위 고정, 움직이는 요소의 칩만 따라다님), 비트 길이(2~4초), 입자의 밀도와 밝기, 마지막 그레이드.

주의할 것:
- 이 파일은 킷보다 먼저 만들어져서 `Dot`, `Halo`, `GlassSlab`, `Cloud`, `Chip` 같은 부품을 파일 안에 직접 갖고 있다. 새 영상에서는 같은 이름의 킷 부품을 import해서 쓴다(내용은 같다).
- `ReviveFinal`은 `<Composition id="ReviveFinal" component={Revive} defaultProps={{bare: true, alt: true, slow: true}} durationInFrames={632} ... />`로 등록돼 있다. `bare`는 큰 제목과 설명 줄을 숨기고, `alt`는 정리된 레이아웃과 짧은 라벨, `slow`는 편지에서 벡터로 가는 구간만 1.6배 느리게 하고 칩을 Title Case로 바꾼다. 새 영상에서는 이런 분기 없이 최종 상태 하나만 만든다.
- `import data from './data.json'`은 실제 데모 가족 데이터다: `{"cards": [{"id": "m_001", "date": "1992-12-15", "imp": 2, "aug": false}, ...116개], "era": [{"date": "1992-01-15", "kind": "song"}, ...403개]}`. 새 영상에서도 가능하면 자료의 실제 숫자로 이런 데이터를 만들어 점을 배치한다.
- 내용(FAxiMILY의 검색과 생성 과정)은 이 제품 이야기다. 새 영상의 내용은 반드시 새 자료에서 가져온다.

`src/Revive.tsx`
```tsx
import React, {useLayoutEffect, useMemo} from 'react';
import {AbsoluteFill, Easing, interpolate, random, useCurrentFrame, useVideoConfig} from 'remotion';
import {ThreeCanvas} from '@remotion/three';
import {useThree} from '@react-three/fiber';
import * as THREE from 'three';
import data from './data.json';

// ── palette & type ────────────────────────────────────────
const BG = '#050506';
const INK = '#F4EFE6';
const COPPER = '#E0784A';
const DIRECT = '#FF8A3D'; // Mom's own memories
const SHARED = '#3DDBB5'; // shared data
const TALK = '#A58CFF'; // multi-turn letters
const ERA = '#F2D9A6'; // crawled era sources
const BAD = '#FF3B3B';
const DIM = '#80868F';
const SUB = '#9FB8FF';
const FONT = "Pretendard, 'Malgun Gothic', 'Segoe UI', sans-serif";
const MONO = "'JetBrains Mono', Consolas, 'Courier New', monospace";

const clamp = {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'} as const;
const ease = Easing.bezier(0.65, 0, 0.35, 1);
const t = (f: number, a: number, b: number) => interpolate(f, [a, b], [0, 1], {...clamp, easing: ease});
const lin = (f: number, a: number, b: number) => interpolate(f, [a, b], [0, 1], clamp);
const mix = (a: number, b: number, k: number) => a + (b - a) * k;
type V3 = [number, number, number];
const mix3 = (a: V3, b: V3, k: number): V3 => [mix(a[0], b[0], k), mix(a[1], b[1], k), mix(a[2], b[2], k)];

// ── real data: demo family p03, reply date 1998-11-25 ─────────
const AS_OF = '1998-11-25';
const cards = data.cards as {id: string; date: string; imp: number}[];
const era = data.era as {date: string}[];
const YEARS = Array.from({length: 18}).map((_, i) => 1992 + i);
const TITLES = [
	'Seo Taiji on TV',
	'My name on the list',
	'Seongsu Bridge falls',
	'Sampoong collapses',
	'I want to make music',
	'First job, record label',
	'Secret résumés at night',
	'Eve of the millennium',
	'Wedding in Mapo',
	'The company closes',
	'World Cup, first steps',
	'Fights about money',
	'Daycare begins',
	'My first laptop',
	'Seoyun turns five',
	'Moving to Ilsan',
	'First day of school',
	'Back to an office',
];
const CUT_I = 1998 - 1992; // slab index of 1998 stays
const SLAB_GAP = 0.27;
const slabY = (i: number) => -2.35 + i * SLAB_GAP;
const SLAB_W = 4.4;
const SLAB_D = 2.6;
const KNOWN = cards.filter((c) => c.date <= AS_OF).length;

// slab particles: each memory = bright dot, each era record = faint dust
type SP = {slab: number; x: number; z: number; color: string; size: number; future: boolean; mem: boolean};
const slabPts: SP[] = [];
YEARS.forEach((y, i) => {
	cards
		.filter((c) => c.date.startsWith(String(y)))
		.forEach((c) =>
			slabPts.push({slab: i, x: (random(`sx${c.id}`) - 0.5) * (SLAB_W - 0.5), z: (random(`sz${c.id}`) - 0.5) * (SLAB_D - 0.4), color: random(`k${c.id}`) < 0.62 ? DIRECT : SHARED, size: 0.05 + c.imp * 0.012, future: c.date > AS_OF, mem: true}),
		);
	era
		.filter((e) => e.date.startsWith(String(y)))
		.forEach((e, j) => slabPts.push({slab: i, x: (random(`ex${y}${j}`) - 0.5) * (SLAB_W - 0.3), z: (random(`ez${y}${j}`) - 0.5) * (SLAB_D - 0.3), color: ERA, size: 0.022, future: e.date > AS_OF, mem: false}));
});

// ── embedding space ───────────────────────────────────────
const SPH_R = 2.5;
const Q = new THREE.Vector3(0.62, 0.42, 0.66).normalize();
const BANDS = [
	{color: DIRECT, tilt: 0.32, y: 0.75, n: 700},
	{color: SHARED, tilt: -0.12, y: 0.0, n: 600},
	{color: TALK, tilt: 0.22, y: -0.85, n: 450},
];
const band = BANDS.flatMap((b, bi) =>
	Array.from({length: b.n}).map((_, i) => {
		const a = random(`ba${bi}${i}`) * Math.PI * 2;
		const r = 0.5 + Math.sqrt(random(`br${bi}${i}`)) * 1.75;
		const h = (random(`bh${bi}${i}`) + random(`bh2${bi}${i}`) - 1) * 0.22;
		const v = new THREE.Vector3(Math.cos(a) * r, h + b.y, Math.sin(a) * r).applyAxisAngle(new THREE.Vector3(1, 0, 0), b.tilt);
		if (v.length() > SPH_R * 0.95) v.setLength(SPH_R * 0.95);
		return {v, c: new THREE.Color(b.color), bi};
	}),
);
const W = {s: 0.75, i: 0.15, r: 0.1};
const rec = (d: string) => Math.pow(0.5, (Date.parse(AS_OF) - Date.parse(d)) / (365.25 * 864e5) / 2);
const CANDS = [
	{id: 'm_045', date: '1998-06-15', imp: 3, cos: 0.81, az: 0.5, kind: 0},
	{id: 'm_038', date: '1998-03-15', imp: 5, cos: 0.79, az: 2.4, kind: 0},
	{id: 'm_028', date: '1997-09-15', imp: 5, cos: 0.74, az: 4.0, kind: 1},
	{id: 'm_032', date: '1997-12-19', imp: 5, cos: 0.72, az: 5.2, kind: 0},
	{id: 'm_037', date: '1998-02-15', imp: 4, cos: 0.7, az: 1.3, kind: 1},
].map((c) => {
	const u = new THREE.Vector3().crossVectors(Q, new THREE.Vector3(0, 1, 0)).normalize();
	const v = new THREE.Vector3().crossVectors(Q, u).normalize();
	const th = Math.acos(c.cos);
	const dir = Q.clone().multiplyScalar(Math.cos(th)).add(u.multiplyScalar(Math.sin(th) * Math.cos(c.az))).add(v.multiplyScalar(Math.sin(th) * Math.sin(c.az))).normalize();
	const a = W.s * c.cos;
	const b = (W.i * (c.imp - 1)) / 4;
	const r = W.r * rec(c.date);
	return {...c, dir, a, b, r, total: a + b + r};
});
const TALK_PIN = new THREE.Vector3(0.35, -0.55, 0.75).normalize();
// multi-turn letters: open questions & promises are pinned, the rest picked by cosine only
const talkDir = (cos: number, az: number) => {
	const u = new THREE.Vector3().crossVectors(Q, new THREE.Vector3(0, 1, 0)).normalize();
	const v = new THREE.Vector3().crossVectors(Q, u).normalize();
	const th = Math.acos(cos);
	return Q.clone().multiplyScalar(Math.cos(th)).add(u.multiplyScalar(Math.sin(th) * Math.cos(az))).add(v.multiplyScalar(Math.sin(th) * Math.sin(az))).normalize();
};
const TALKS = [
	{pinned: true, cos: 0, dir: TALK_PIN},
	{pinned: true, cos: 0, dir: new THREE.Vector3(-0.5, -0.6, 0.6).normalize()},
	{pinned: false, cos: 0.66, dir: talkDir(0.66, 3.6)},
	{pinned: false, cos: 0.61, dir: talkDir(0.61, 4.7)},
	{pinned: false, cos: 0.55, dir: talkDir(0.55, 2.9)},
	{pinned: false, cos: 0.48, dir: talkDir(0.48, 5.6)},
];
const LANE_Y = -4.0;
const laneX = (j: number) => 3.7 + j * 0.62;
const tileH = (tk: {pinned: boolean; cos: number}) => (tk.pinned ? 0.85 : (0.85 * tk.cos) / 0.7);
const byCos = [...CANDS].sort((p, q) => q.cos - p.cos).map((c) => c.id);
const byTot = [...CANDS].sort((p, q) => q.total - p.total).map((c) => c.id);
const colX = (r: number) => 3.7 + r * 0.72;
const COL_BASE = -1.7;
const COL_H = 3.4;

// 1,024-d letter embedding rods (32 × 32)
const RODS = Array.from({length: 1024}).map((_, i) => {
	const g = (random(`g1${i}`) + random(`g2${i}`) + random(`g3${i}`) - 1.5) / 1.5;
	return {x: ((i % 32) - 15.5) * 0.075, z: (Math.floor(i / 32) - 15.5) * 0.075, h: g};
});

// ── tokens (letter text stays Korean) ─────────────────────
type Tok = {s: string; src?: 0 | 1 | 2 | 3; bad?: 'future' | 'anachronism'; br?: boolean; fix?: string; brAlt?: boolean};
const TOKS: Tok[] = [
	{s: '서윤아,'}, {s: '면접', src: 1}, {s: '떨어졌다는'}, {s: '편지', src: 1}, {s: '읽고'}, {s: '한참', src: 3}, {s: '앉아'}, {s: '있었어.', br: true},
	{s: '요즘'}, {s: '라디오만', src: 2}, {s: '켜면'}, {s: '핑클', src: 2}, {s: "'루비'가", src: 2}, {s: '나오더라.', br: true},
	{s: '엄마도', src: 3}, {s: '작년에', src: 0}, {s: '동기들', src: 0}, {s: '짐', src: 0}, {s: '싸는'}, {s: '걸'}, {s: '보며', brAlt: true}, {s: '이력서만', src: 0}, {s: '몰래', src: 0}, {s: '써'}, {s: '뒀었거든.', br: true},
	{s: '답장은'}, {s: '카톡으로', bad: 'anachronism', fix: '팩스로'}, {s: '줘.'},
];
const GEN0 = 300;
const GEN_STEP = 1.55;
const tokAt = (i: number) => GEN0 + i * GEN_STEP;

// ── camera ────────────────────────────────────────────────
const KEYS: {f: number; pos: V3; look: V3}[] = [
	{f: 0, pos: [0, 1.5, 10], look: [0, 0.3, 0]},
	{f: 36, pos: [-0.3, 0.75, 3.0], look: [-0.3, 0.66, 0.55]},
	{f: 41, pos: [-0.3, 0.72, 2.0], look: [-0.3, 0.66, 0.55]},
	{f: 42, pos: [2.6, 3.2, 10.5], look: [0, 0.1, 0]},
	{f: 128, pos: [3.4, 2.4, 9.8], look: [0, 0.0, 0]},
	{f: 129, pos: [0, 2.2, 5.2], look: [0, 0.2, 0]},
	{f: 158, pos: [0, 1.4, 6.8], look: [0, 0.2, 0]},
	{f: 182, pos: [0.3, 0.9, 10.2], look: [0.4, 0.55, 0]},
	{f: 222, pos: [0.4, 0.8, 10.4], look: [0.4, 0.55, 0]},
	{f: 242, pos: [2.4, 0.3, 12.6], look: [2.4, -0.45, 0]},
	{f: 288, pos: [2.5, 0.3, 12.8], look: [2.5, -0.45, 0]},
	{f: 289, pos: [0, 0, 11], look: [0, 0, 0]},
	{f: 425, pos: [0, 0, 11], look: [0, 0, 0]},
	{f: 426, pos: [0, 1.6, 8.2], look: [0, 0.5, 0]},
	{f: 450, pos: [0, 1.9, 9.4], look: [0, 0.6, 0]},
];
const oldCamAt = (f: number) => {
	let i = 0;
	while (i < KEYS.length - 2 && f >= KEYS[i + 1].f) i++;
	const a = KEYS[i];
	const b = KEYS[i + 1];
	const k = b.f - a.f <= 1 ? (f >= b.f ? 1 : 0) : t(f, a.f, b.f);
	return {pos: mix3(a.pos, b.pos, k), look: mix3(a.look, b.look, k)};
};
const FOV = 38;
// ── v6 staging: world is a hologram above the dead fax ──
const S = 0.62;
const OY = 4.0;
const SLOT: V3 = [-0.3, 0.75, 0.55];
const F0 = 70;
const F1 = 520;
const remap = (f: number) => 42 + ((Math.min(Math.max(f, F0), F1) - F0) * 384) / 450;
const inv = (g: number) => F0 + ((g - 42) * 450) / 384;
const xfOf = (g: number) => {
	const e = t(g, 42, 60);
	return {s: mix(0.03, S, e), o: mix3(SLOT, [0, OY, 0], e)};
};
const xfV = (g: number, v: THREE.Vector3) => {
	const {s, o} = xfOf(g);
	return v.multiplyScalar(s).add(new THREE.Vector3(...o));
};
const camWorld = (g: number) => {
	const c = oldCamAt(g);
	const P: V3 = [c.pos[0] * S, c.pos[1] * S + OY, c.pos[2] * S];
	const L: V3 = [c.look[0] * S, c.look[1] * S + OY, c.look[2] * S];
	const k = g < 129 ? 1.5 : g < 289 ? 1.32 : 1;
	const dy = g < 129 ? 0.55 : g < 289 ? 0.95 : 0;
	return {pos: [L[0] + (P[0] - L[0]) * k, L[1] + (P[1] - L[1]) * k - dy, L[2] + (P[2] - L[2]) * k] as V3, look: [L[0], L[1] - dy, L[2]] as V3};
};
const INTRO_A = {pos: [3.4, 2.2, 8.4] as V3, look: [0, 0.4, 0] as V3};
const INTRO_B = {pos: [0.6, 2.9, 10.4] as V3, look: [0, 2.5, 0] as V3};
const OUT_A = {pos: [0, 2.3, 9.0] as V3, look: [0, 0.9, 0] as V3};
const OUT_B = {pos: [0, 2.1, 9.4] as V3, look: [0, 0.55, 0] as V3};
const camNew = (f: number) => {
	if (f < F0) {
		const k = t(f, 0, F0);
		return {pos: mix3(INTRO_A.pos, INTRO_B.pos, k), look: mix3(INTRO_A.look, INTRO_B.look, k)};
	}
	if (f < F1) {
		const w = camWorld(remap(f));
		const b = t(f, F0, F0 + 34);
		return {pos: mix3(INTRO_B.pos, w.pos, b), look: mix3(INTRO_B.look, w.look, b)};
	}
	const k = t(f, F1, 600);
	return {pos: mix3(OUT_A.pos, OUT_B.pos, k), look: mix3(OUT_A.look, OUT_B.look, k)};
};
const camAt = (g: number) => camNew(inv(g));
const CameraRig: React.FC<{f: number}> = ({f}) => {
	const {camera} = useThree();
	const {pos, look} = camAt(f);
	useLayoutEffect(() => {
		camera.position.set(...pos);
		camera.lookAt(...look);
		(camera as THREE.PerspectiveCamera).fov = FOV;
		camera.updateProjectionMatrix();
	});
	return null;
};
const projCam = new THREE.PerspectiveCamera(FOV, 1920 / 1080, 0.1, 200);
const toScreen = (f: number, p: V3 | THREE.Vector3) => {
	const {pos, look} = camAt(f);
	projCam.position.set(...pos);
	projCam.lookAt(...look);
	projCam.updateMatrixWorld();
	projCam.updateProjectionMatrix();
	const v = xfV(f, Array.isArray(p) ? new THREE.Vector3(...p) : p.clone()).project(projCam);
	return {x: (v.x * 0.5 + 0.5) * 1920, y: (-v.y * 0.5 + 0.5) * 1080};
};

// ── primitives ────────────────────────────────────────────
const Halo: React.FC<{p: V3; r: number; color: string; o: number}> = ({p, r, color, o}) =>
	o <= 0.001 ? null : (
		<mesh position={p}>
			<sphereGeometry args={[r, 14, 10]} />
			<meshBasicMaterial color={color} transparent opacity={o} blending={THREE.AdditiveBlending} depthWrite={false} />
		</mesh>
	);
const Dot: React.FC<{p: V3; r: number; color: string; o: number; glow?: number}> = ({p, r, color, o, glow = 0.18}) =>
	o <= 0.001 ? null : (
		<group position={p}>
			<mesh>
				<sphereGeometry args={[r, 14, 10]} />
				<meshBasicMaterial color={color} transparent opacity={o} />
			</mesh>
			<Halo p={[0, 0, 0]} r={r * 3} color={color} o={glow * o} />
		</group>
	);
const Line3: React.FC<{pts: V3[]; color: string; o?: number}> = ({pts, color, o = 1}) => {
	const obj = useMemo(() => new THREE.Line(new THREE.BufferGeometry(), new THREE.LineBasicMaterial({transparent: true})), []);
	obj.geometry.dispose();
	obj.geometry = new THREE.BufferGeometry().setFromPoints(pts.map((p) => new THREE.Vector3(...p)));
	const m = obj.material as THREE.LineBasicMaterial;
	m.color.set(color);
	m.opacity = o;
	return o <= 0.001 ? null : <primitive object={obj} />;
};
const Box: React.FC<{p: V3; s: V3; color: string; o?: number; em?: number; rot?: V3}> = ({p, s, color, o = 1, em = 0, rot = [0, 0, 0]}) =>
	o <= 0.001 ? null : (
		<mesh position={p} rotation={rot}>
			<boxGeometry args={s} />
			<meshStandardMaterial color={color} emissive={color} emissiveIntensity={em} transparent={o < 1} opacity={o} roughness={0.45} metalness={0.25} />
		</mesh>
	);
const GlassSlab: React.FC<{p: V3; s: V3; edge: string; o: number; fill?: string; rot?: V3}> = ({p, s, edge, o, fill = '#1A1F26', rot = [0, 0, 0]}) => {
	const edges = useMemo(() => new THREE.EdgesGeometry(new THREE.BoxGeometry(...s)), [s[0], s[1], s[2]]);
	return o <= 0.001 ? null : (
		<group position={p} rotation={rot}>
			<mesh>
				<boxGeometry args={s} />
				<meshStandardMaterial color={fill} emissive={edge} emissiveIntensity={0.08} transparent opacity={0.32 * o} roughness={0.2} metalness={0.4} depthWrite={false} />
			</mesh>
			<lineSegments geometry={edges}>
				<lineBasicMaterial color={edge} transparent opacity={0.9 * o} />
			</lineSegments>
		</group>
	);
};

// particle cloud with per-frame colours/positions
const Cloud: React.FC<{pos: Float32Array; col: Float32Array; size: number; o: number}> = ({pos, col, size, o}) => {
	const obj = useMemo(() => {
		const g = new THREE.BufferGeometry();
		g.setAttribute('position', new THREE.BufferAttribute(new Float32Array(pos.length), 3));
		g.setAttribute('color', new THREE.BufferAttribute(new Float32Array(col.length), 3));
		return new THREE.Points(g, new THREE.PointsMaterial({size, vertexColors: true, transparent: true, blending: THREE.AdditiveBlending, depthWrite: false, sizeAttenuation: true}));
	}, [pos.length]);
	(obj.geometry.getAttribute('position') as THREE.BufferAttribute).copyArray(pos).needsUpdate = true;
	(obj.geometry.getAttribute('color') as THREE.BufferAttribute).copyArray(col).needsUpdate = true;
	(obj.material as THREE.PointsMaterial).opacity = o;
	(obj.material as THREE.PointsMaterial).size = size;
	return o <= 0.001 ? null : <primitive object={obj} />;
};

// instanced 1,024 rods
const Rods: React.FC<{f: number; o: number; grow: number; collapse: number}> = ({f, o, grow, collapse}) => {
	const inst = useMemo(() => {
		const m = new THREE.InstancedMesh(new THREE.BoxGeometry(0.05, 1, 0.05), new THREE.MeshStandardMaterial({vertexColors: false, emissive: '#FF9A5A', emissiveIntensity: 0.6, color: '#FF9A5A', transparent: true}), 1024);
		const c = new THREE.Color();
		RODS.forEach((r, i) => m.setColorAt(i, c.set(r.h > 0 ? '#FFB07A' : '#7FB8FF')));
		return m;
	}, []);
	const d = new THREE.Object3D();
	RODS.forEach((r, i) => {
		const wave = Math.sin(f * 0.15 + i * 0.37) * 0.04;
		const h = Math.max(0.02, Math.abs(r.h + wave) * 1.1 * grow * (1 - collapse));
		d.position.set(r.x * (1 - collapse), (h / 2) * Math.sign(r.h || 1) - 0.4, r.z * (1 - collapse));
		d.scale.set(1, h, 1);
		d.updateMatrix();
		inst.setMatrixAt(i, d.matrix);
	});
	inst.instanceMatrix.needsUpdate = true;
	(inst.material as THREE.MeshStandardMaterial).opacity = o;
	return o <= 0.001 ? null : <primitive object={inst} />;
};

// ── fax ───────────────────────────────────────────────────
const Fax: React.FC<{f: number; o: number; scan: number; print: number}> = ({f, o, scan, print}) =>
	o <= 0.001 ? null : (
		<group>
			<Box p={[0, 0, 0]} s={[5, 1.3, 3]} color="#2A2D33" o={o} />
			<Box p={[0, 0.78, -0.6]} s={[4.4, 0.26, 1.6]} color="#23262B" o={o} />
			<Box p={[1.7, 0.67, 1.05]} s={[1.0, 0.04, 0.6]} color="#30343A" o={o} />
			{Array.from({length: 12}).map((_, i) => (
				<Box key={i} p={[1.35 + (i % 4) * 0.23, 0.7, 0.85 + Math.floor(i / 4) * 0.18]} s={[0.14, 0.05, 0.1]} color="#3A3F46" o={o} />
			))}
			<Box p={[-0.3, 0.68, 0.55]} s={[3.6, 0.05, 0.06]} color={INK} o={o * scan} em={2.5} />
			<mesh position={[-0.3, 0.68, 0.55]}>
				<boxGeometry args={[3.9, 0.4, 0.4]} />
				<meshBasicMaterial color={INK} transparent opacity={0.12 * scan * o} blending={THREE.AdditiveBlending} depthWrite={false} />
			</mesh>
			{print > 0 && (
				<mesh position={[-0.3, 0.7 + print * 1.25, 0.2 - print * 0.42]} rotation={[-0.32, 0, 0]}>
					<planeGeometry args={[3.0, print * 2.6]} />
					<meshStandardMaterial color="#EDE6D6" side={THREE.DoubleSide} emissive="#EDE6D6" emissiveIntensity={0.2} />
				</mesh>
			)}
			{Array.from({length: 60}).map((_, i) => (
				<mesh key={i} position={[random(`dx${i}`) * 9 - 4.5, ((random(`dy${i}`) * 5 - f * 0.01 * (0.4 + random(`ds${i}`)) + 50) % 5) - 1.5, random(`dz${i}`) * 5 - 1]}>
					<sphereGeometry args={[0.01 + random(`dr${i}`) * 0.018, 6, 4]} />
					<meshBasicMaterial color="#9C968A" transparent opacity={0.55 * o * (1 - print)} />
				</mesh>
			))}
		</group>
	);

// ── world ────────────────────────────────────────────────
const plane1 = (f: number) => mix(slabY(17) + 0.4, (slabY(CUT_I) + slabY(CUT_I + 1)) / 2, t(f, 64, 104));

const World: React.FC<{f: number}> = ({f}) => {
	// 01
	const s1 = t(f, 42, 56) * (1 - t(f, 124, 129));
	const py = plane1(f);
	const lift = t(f, 104, 122);
	// 02
	const s2 = t(f, 129, 134) * (1 - t(f, 284, 289));
	const rodsGrow = t(f, 132, 148);
	const rodsCollapse = t(f, 156, 170);
	const sph = t(f, 164, 180);
	const qOn = t(f, 168, 180);
	const bright = t(f, 180, 196);
	const vecs = t(f, 186, 200);
	const pull = t(f, 226, 244);
	const grow2 = t(f, 248, 262);
	const swap = t(f, 266, 280);
	// 03
	const s3 = t(f, 289, 296) * (1 - t(f, 420, 426));

	// slab particles buffers
	const sp = useMemo(() => ({p: new Float32Array(slabPts.length * 3), c: new Float32Array(slabPts.length * 3)}), []);
	const tmp = new THREE.Color();
	slabPts.forEach((q, i) => {
		const above = q.slab > CUT_I || (q.slab === CUT_I && q.future);
		const passed = slabY(q.slab) > py - 0.02;
		const grey = above && passed;
		const scat = q.slab > CUT_I ? lift : 0;
		const y = slabY(q.slab) + 0.03 + scat * (1.5 + random(`u${i}`) * 3);
		sp.p[i * 3] = q.x + (random(`v${i}`) - 0.5) * scat * 2;
		sp.p[i * 3 + 1] = y;
		sp.p[i * 3 + 2] = q.z + (random(`w${i}`) - 0.5) * scat * 2;
		tmp.set(grey ? '#4A4E55' : q.color).multiplyScalar((q.mem ? 1 : 0.55) * (1 - scat));
		sp.c[i * 3] = tmp.r;
		sp.c[i * 3 + 1] = tmp.g;
		sp.c[i * 3 + 2] = tmp.b;
	});

	// band buffers (brightness = cos to q)
	const bp = useMemo(() => ({p: new Float32Array(band.length * 3), c: new Float32Array(band.length * 3)}), []);
	const rot = new THREE.Matrix4().makeRotationY((f - 164) * 0.004);
	band.forEach((b, i) => {
		const v = b.v.clone().applyMatrix4(rot);
		bp.p[i * 3] = v.x;
		bp.p[i * 3 + 1] = v.y;
		bp.p[i * 3 + 2] = v.z;
		const cos = v.clone().normalize().dot(Q);
		const k = mix(0.55, Math.max(0.06, Math.pow(Math.max(cos, 0), 3) * 1.4), bright) * (1 - pull * 0.55);
		bp.c[i * 3] = b.c.r * k;
		bp.c[i * 3 + 1] = b.c.g * k;
		bp.c[i * 3 + 2] = b.c.b * k;
	});

	const qTip: V3 = [Q.x * SPH_R * 1.15, Q.y * SPH_R * 1.15, Q.z * SPH_R * 1.15];
	return (
		<>
			{/* ── 01 time-indexed slabs ── */}
			{s1 > 0.001 &&
				YEARS.map((y, i) => {
					const future = i > CUT_I;
					const appear = t(f, 42 + i * 0.9, 52 + i * 0.9);
					const passed = slabY(i) > py - 0.02 && future;
					const up = future ? lift * (1.2 + (i - CUT_I) * 0.15) : 0;
					return <GlassSlab key={y} p={[0, slabY(i) + up, 0]} s={[SLAB_W, 0.16, SLAB_D]} edge={passed ? '#3C4047' : COPPER} fill={passed ? '#15171A' : '#2A1A12'} o={s1 * appear * (future ? 1 - lift : 1)} />;
				})}
			<Cloud pos={sp.p} col={sp.c} size={0.11} o={s1} />
			{s1 > 0.001 && (
				<group position={[0, py, 0]}>
					<mesh rotation={[-Math.PI / 2, 0, 0]}>
						<planeGeometry args={[SLAB_W + 1.2, SLAB_D + 1.0]} />
						<meshBasicMaterial color={INK} transparent opacity={0.1 * t(f, 58, 66) * (1 - lift)} side={THREE.DoubleSide} blending={THREE.AdditiveBlending} depthWrite={false} />
					</mesh>
					<Line3 pts={[[-(SLAB_W + 1.2) / 2, 0, (SLAB_D + 1) / 2], [(SLAB_W + 1.2) / 2, 0, (SLAB_D + 1) / 2]]} color={INK} o={t(f, 58, 66) * s1} />
					<Line3 pts={[[(SLAB_W + 1.2) / 2, 0, (SLAB_D + 1) / 2], [(SLAB_W + 1.2) / 2, 0, -(SLAB_D + 1) / 2]]} color={INK} o={t(f, 58, 66) * s1} />
				</group>
			)}

			{/* ── 02 letter → 1,024-d embedding → q into the space ── */}
			{s2 > 0.001 && (
				<group>
					<Rods f={f} o={s2 * rodsGrow * (1 - lin(f, 166, 172))} grow={rodsGrow} collapse={rodsCollapse} />
					<Box p={[0, -0.42, 0]} s={[0.5, 0.02, 0.34]} color={INK} em={1.5} o={s2 * (1 - rodsGrow)} />
					{/* glass sphere */}
					<mesh>
						<sphereGeometry args={[SPH_R, 64, 40]} />
						<meshPhysicalMaterial color="#9DB4CC" transparent opacity={0.06 * sph * s2} roughness={0.05} metalness={0.1} side={THREE.DoubleSide} depthWrite={false} />
					</mesh>
					<mesh>
						<sphereGeometry args={[SPH_R, 24, 16]} />
						<meshBasicMaterial color="#6C7A8A" wireframe transparent opacity={0.07 * sph * s2} />
					</mesh>
					<Cloud pos={bp.p} col={bp.c} size={0.05} o={sph * s2} />
					{/* q */}
					<Line3 pts={[[0, 0, 0], mix3([0, 0, 0], qTip, qOn)]} color={INK} o={qOn * s2} />
					<Dot p={mix3([0, 0, 0], qTip, qOn)} r={0.06} color={INK} o={qOn * s2} glow={0.4} />
					<Box p={[0, 0, 0]} s={[0.34, 0.22, 0.02]} color={INK} em={1.4} o={sph * s2 * (1 - pull)} />
					{/* candidate vectors + θ arcs */}
					{CANDS.map((c, i) => {
						const home: V3 = [c.dir.x * SPH_R * 0.82, c.dir.y * SPH_R * 0.82, c.dir.z * SPH_R * 0.82];
						const rank = mix(byCos.indexOf(c.id), byTot.indexOf(c.id), swap);
						const top: V3 = [colX(rank), COL_BASE + c.a * COL_H * 1 + 0.12, 0];
						const p = mix3(home, top, pull);
						const arc: V3[] = Array.from({length: 22}).map((_, s) => {
							const d = Q.clone().lerp(c.dir, s / 21).normalize().multiplyScalar(0.55 + i * 0.16);
							return [d.x, d.y, d.z];
						});
						const col = c.kind ? SHARED : DIRECT;
						return (
							<group key={c.id}>
								<Line3 pts={[[0, 0, 0], home]} color={col} o={vecs * (1 - pull) * s2} />
								{i < 3 && <Line3 pts={arc} color={col} o={vecs * (1 - pull) * s2} />}
								<Dot p={p} r={0.075} color={col} o={sph * s2} glow={0.35 + vecs * 0.3} />
							</group>
						);
					})}
					{TALKS.map((tk, j) => {
						const home: V3 = [tk.dir.x * SPH_R * 0.8, tk.dir.y * SPH_R * 0.8, tk.dir.z * SPH_R * 0.8];
						const arrive = tk.pinned ? t(f, 226 + j * 4, 242 + j * 4) : t(f, 250 + (j - 2) * 3, 264 + (j - 2) * 3);
						const h = tileH(tk);
						const top: V3 = [laneX(j), LANE_Y + h + 0.1, 0];
						const p = mix3(home, top, arrive);
						return (
							<group key={j}>
								<Line3 pts={[[0, 0, 0], home]} color={TALK} o={vecs * (1 - arrive) * s2 * (tk.pinned ? 1 : 0.6)} />
								<Dot p={p} r={tk.pinned ? 0.08 : 0.06} color={TALK} o={sph * s2} glow={tk.pinned ? 0.55 : 0.3} />
								<Box p={[laneX(j), LANE_Y + (h * arrive) / 2, 0]} s={[0.4, Math.max(h * arrive, 0.001), 0.4]} color={TALK} o={s2 * (arrive > 0.02 ? 1 : 0)} em={tk.pinned ? 0.8 : 0.45} />
								{tk.pinned && <Halo p={[laneX(j), LANE_Y + h + 0.1, 0]} r={0.28} color="#E6DDFF" o={0.25 * s2 * Math.max(0, (arrive - 0.9) / 0.1)} />}
							</group>
						);
					})}
					{/* score columns */}
					{CANDS.map((c) => {
						const rank = mix(byCos.indexOf(c.id), byTot.indexOf(c.id), swap);
						const x = colX(rank);
						const ha = c.a * COL_H * pull;
						const hb = c.b * COL_H * grow2;
						const hr = c.r * COL_H * grow2;
						const o = s2 * pull;
						return (
							<group key={c.id}>
								<Box p={[x, COL_BASE + ha / 2, 0]} s={[0.42, Math.max(ha, 0.001), 0.42]} color={c.kind ? SHARED : DIRECT} o={o * 0.95} em={0.55} />
								<Box p={[x, COL_BASE + ha + hb / 2, 0]} s={[0.42, Math.max(hb, 0.001), 0.42]} color="#FFD7B5" o={o} em={0.45} />
								<Box p={[x, COL_BASE + ha + hb + hr / 2, 0]} s={[0.42, Math.max(hr, 0.001), 0.42]} color={INK} o={o} em={0.5} />
							</group>
						);
					})}
				</group>
			)}

			{/* ── 03 context sheets ── */}
			{s3 > 0.001 &&
				[0, 1, 2, 3].map((i) => {
					const on = t(f, 290 + i * 5, 304 + i * 5);
					const col = [DIRECT, TALK, ERA, INK][i];
					const y = 1.65 - i * 1.1;
					const pulse = TOKS.some((tk, j) => tk.src === i && f >= tokAt(j) && f < tokAt(j) + 6) ? 1 : 0;
					return (
						<group key={i} position={[-5.0, y + (1 - on) * 0.6, 0]} rotation={[0.55, 0.42, 0]}>
							<GlassSlab p={[0, 0, 0]} s={[2.9, 0.06, 1.5]} edge={col} fill="#14171C" o={s3 * on} />
							<Halo p={[0, 0, 0]} r={0.9} color={col} o={0.08 * pulse * s3} />
							{i === 0 && CANDS.map((c, j) => <Dot key={c.id} p={[-1.0 + j * 0.5, 0.06, 0]} r={0.06} color={c.kind ? SHARED : DIRECT} o={s3 * on} />)}
							{i === 1 && [0, 1, 2].map((j) => <Box key={j} p={[-0.8 + j * 0.8, 0.06, 0]} s={[0.4, 0.03, 0.28]} color={TALK} o={s3 * on} em={0.8} />)}
							{i === 2 &&
								Array.from({length: 40}).map((_, j) => <Box key={j} p={[-1.25 + (j % 10) * 0.28, 0.05, -0.5 + Math.floor(j / 10) * 0.32]} s={[0.18, 0.02, 0.2]} color={ERA} o={s3 * on * 0.8} em={0.5} />)}
							{i === 3 && [0, 1, 2].map((j) => <Box key={j} p={[-0.95 + j * 0.95, 0.05, 0]} s={[0.8, 0.02, 1.1]} color={INK} o={s3 * on * 0.35} em={0.6} />)}
						</group>
					);
				})}
		</>
	);
};

// ── overlay (all English except the letter) ───────────────
let HIDE_LINE = false;
let HIDE_TITLE = false;
let ALT = false;
let FINAL = false;
const cap = (lo: string, up: string) => (FINAL ? up : lo);
const Chip: React.FC<{x: number; y: number; o: number; size?: number; color?: string; align?: 'l' | 'c' | 'r'; children: React.ReactNode}> = ({x, y, o, size = 34, color = SUB, align = 'l', children}) =>
	o <= 0.001 ? null : (
		<div style={{position: 'absolute', left: x, top: y, transform: `translate(${align === 'c' ? '-50%' : align === 'r' ? '-100%' : '0'}, -50%) scale(${0.94 + 0.06 * o})`, transformOrigin: align === 'r' ? 'right center' : align === 'c' ? 'center' : 'left center', opacity: o, fontFamily: MONO, fontWeight: 700, fontSize: size, color, whiteSpace: 'nowrap', padding: `${size * 0.18}px ${size * 0.42}px`, border: `2px solid ${color}`, borderRadius: size * 0.28, background: `${color}22`, boxShadow: `0 0 28px ${color}44`, letterSpacing: 0.5}}>
			{children}
		</div>
	);
const Caption: React.FC<{f: number; a: number; b: number; idx: string; term: string; sub?: string; line: string}> = ({f, a, b, idx, term, sub, line}) => {
	const o = t(f, a, a + 10) * (1 - t(f, b - 10, b));
	if (o <= 0.001 || HIDE_TITLE) return null;
	return (
		<div style={{position: 'absolute', left: 90, top: 56, opacity: o, transform: `translateY(${(1 - t(f, a, a + 14)) * 12}px)`}}>
			<div style={{fontFamily: MONO, fontSize: 22, color: DIM, letterSpacing: 4}}>{idx}</div>
			<div style={{fontFamily: FONT, fontSize: 68, color: INK, fontWeight: 800, marginTop: 6, letterSpacing: -1, lineHeight: 1.1}}>
				{term}
				{sub && <span style={{fontFamily: MONO, fontSize: 34, fontWeight: 500, color: SUB, letterSpacing: 0}}> / {sub}</span>}
			</div>
			{!HIDE_LINE && <div style={{fontFamily: FONT, fontSize: 31, color: '#D8D2C7', marginTop: 14}}>{line}</div>}
		</div>
	);
};
const Pin: React.FC<{x: number; y: number; o: number; color?: string; size?: number; align?: 'l' | 'c' | 'r'; font?: string; weight?: number; children: React.ReactNode}> = ({x, y, o, color = INK, size = 24, align = 'l', font = FONT, weight = 500, children}) =>
	o <= 0.001 ? null : (
		<div style={{position: 'absolute', left: x, top: y, transform: `translate(${align === 'c' ? '-50%' : align === 'r' ? '-100%' : '0'}, -50%)`, fontFamily: font, fontSize: size, fontWeight: weight, color, opacity: o, whiteSpace: 'nowrap', textShadow: `0 0 14px ${BG}, 0 0 4px ${BG}`}}>
			{children}
		</div>
	);
const Leader: React.FC<{from: {x: number; y: number}; to: {x: number; y: number}; color: string; o: number}> = ({from, to, color, o}) =>
	o <= 0.001 ? null : (
		<svg width={1920} height={1080} style={{position: 'absolute', left: 0, top: 0, opacity: o}}>
			<circle cx={from.x} cy={from.y} r={5} fill="none" stroke={color} strokeWidth={1.6} />
			<polyline points={`${from.x},${from.y} ${to.x - 30},${to.y} ${to.x},${to.y}`} fill="none" stroke={color} strokeWidth={1.5} />
		</svg>
	);

let TOK_FS = 34;
const tokW = (s: string) => [...s].reduce((a, ch) => a + (/[\uAC00-\uD7A3]/.test(ch) ? TOK_FS * 0.9 : TOK_FS * 0.38), 0) + 12;
const Overlay: React.FC<{f: number}> = ({f}) => {
	// 01
	const py = plane1(f);
	const left = cards.filter((c) => {
		const yi = Number(c.date.slice(0, 4)) - 1992;
		return slabY(yi) <= py || c.date <= AS_OF;
	}).length;
	const shownLeft = f < 64 ? cards.length : Math.round(mix(cards.length, left, 1));
	const asOfP = toScreen(f, [(SLAB_W + 1.2) / 2, py, (SLAB_D + 1) / 2]);
	const o1 = t(f, 60, 68) * (1 - t(f, 120, 128));
	// 02
	const rodP = toScreen(f, [1.3, 0.6, 0]);
	const qP = toScreen(f, new THREE.Vector3(Q.x, Q.y, Q.z).multiplyScalar(SPH_R * 1.28));
	const thP = toScreen(f, Q.clone().lerp(CANDS[0].dir, 0.5).normalize().multiplyScalar(0.95));
	const bandAnchor = (bi: number) => toScreen(f, new THREE.Vector3(SPH_R * 0.92, BANDS[bi].y * 1.0, 0.3));
	const o2l = t(f, 186, 196) * (1 - t(f, 226, 236));
	const colTop = toScreen(f, [colX(2), COL_BASE + COL_H * 0.95, 0]);
	const colBot = toScreen(f, [colX(2), COL_BASE - 0.4, 0]);
	const laneP = (j: number, y: number) => toScreen(f, [laneX(j), y, 0]);
	const laneO = (a: number) => t(f, a, a + 8) * (1 - t(f, 280, 288));
	// 03
	const sheetP = (i: number) => toScreen(f, [-3.35, 1.65 - i * 1.1, 0]);
	const o3 = t(f, 296, 306) * (1 - t(f, 418, 424));
	const tokO = t(f, 296, 300) * (1 - t(f, 418, 424));
	// token layout
	let line = 0;
	let col = 0;
	const lay = TOKS.map((tk, i) => {
		const p = {line, col, i};
		col += 1;
		if (tk.br || (ALT && tk.brAlt)) {
			line++;
			col = 0;
		}
		return p;
	});
	// verification
	const scanY = interpolate(f, [366, 388], [300, 820], clamp);
	const scanO = t(f, 362, 366) * (1 - t(f, 388, 394));
	const purge = t(f, 392, 400);
	const disp = (tk: Tok) => (tk.fix && f >= 398 ? tk.fix : tk.s);
	const BAD_LINES: number[] = [];
	const _unused = [...new Set(TOKS.map((tk, j) => (tk.bad ? lay[j].line : -1)).filter((l) => l >= 0))];
	const FIXES: Record<number, {s: string; note: string}> = {
		2: {s: '요즘은 밤마다 FM 음악도시 듣다가 잠들어.', note: 'fixed / grounded in era source: FM Music City (1997-10~)'},
		4: {s: '답장은 또 팩스로 보내 줘.', note: 'fixed / a medium that existed in 1998'},
	};
	const LINE_H = 96;
	const X0 = ALT ? 1010 : 820;
	const Y0 = 330;
	const lineRemoved = (ln: number) => TOKS.filter((_, j) => lay[j].line === ln).every((tk) => tk.bad === 'future');
	const yOfLine = (ln: number) => {
		let y = Y0 + ln * LINE_H;
		return y;
	};
	const tokScreen = (i: number) => {
		const l = lay[i];
		const before = TOKS.slice(0, i).filter((_, j) => lay[j].line === l.line);
		const w = before.reduce((s, tk) => s + tokW(disp(tk)) + 9, 0);
		return {x: X0 + w, y: yOfLine(l.line)};
	};
	const current = TOKS.findIndex((_, i) => f < tokAt(i) + GEN_STEP) ;
	return (
		<AbsoluteFill>
			{/* 01 */}
			<Caption f={f} a={50} b={128} idx="01" term="Temporal Pre-filtering" sub="pgvector" line="Rewind to the reply date. Anything after it simply hasn't happened yet." />
			<Pin x={asOfP.x + 24} y={asOfP.y} o={o1} size={40} font={MONO} weight={600}>
				as_of 1998.11.25
			</Pin>
			<Pin x={asOfP.x + 24} y={asOfP.y + 44} o={ALT ? 0 : o1} size={24} font={MONO} color={SUB}>
				WHERE occurred_on ≤ as_of
			</Pin>
			{YEARS.map((y, i) => {
				const p = toScreen(f, [-SLAB_W / 2, slabY(i) + (i > CUT_I ? t(f, 104, 122) * (1.2 + (i - CUT_I) * 0.15) : 0), SLAB_D / 2]);
				const passed = i > CUT_I && slabY(i) > py - 0.02;
				return (
					<Pin key={y} x={p.x - 18} y={p.y} o={t(f, 46 + i, 56 + i) * (1 - t(f, 120, 128)) * (i > CUT_I ? 1 - t(f, 104, 116) : 1)} align="r" size={19} color={passed ? '#4A4E55' : '#E9C3A8'} font={MONO}>
						{y} <span style={{fontFamily: FONT, color: passed ? '#4A4E55' : '#B9B2A5'}}>{TITLES[i]}</span>
					</Pin>
				);
			})}
			<Pin x={1830} y={980} o={t(f, 62, 70) * (1 - t(f, 120, 128))} align="r" size={30} font={MONO} color={DIM}>
				searchable memories <span style={{color: INK, fontSize: 64, fontWeight: 700}}>{f < 104 ? shownLeft : KNOWN}</span> / {cards.length}
			</Pin>

			{/* 02 */}
			<Caption f={f} a={132} b={284} idx="02" term="Hybrid Re-ranking" sub="BGE-M3 / 1,024-d" line="Closer in meaning shines brighter. Importance and recency set the final order." />
			<Pin x={rodP.x + 20} y={rodP.y} o={t(f, 140, 148) * (1 - t(f, 160, 166))} size={40} font={MONO} weight={600} color={'#FFB07A'}>
				letter → 1,024-d vector
			</Pin>
			<Pin x={qP.x + 16} y={qP.y - 10} o={t(f, 176, 184) * (1 - t(f, 226, 234))} size={40} font={MONO} weight={700}>
				q
			</Pin>
			<Pin x={thP.x} y={thP.y} o={t(f, 192, 200) * (1 - t(f, 226, 234))} align="c" size={44} font={MONO} weight={700} color={DIRECT}>
				cos θ
			</Pin>
			{[
				{bi: 0, t: "Mom's own memories", c: DIRECT},
				{bi: 1, t: 'Shared data', c: SHARED},
				{bi: 2, t: 'Multi-turn letters', c: TALK},
			].map((b) => {
				const a = bandAnchor(b.bi);
				const to = {x: 1420, y: a.y};
				return (
					<React.Fragment key={b.bi}>
						<Leader from={a} to={to} color={b.c} o={o2l} />
						<Pin x={to.x + 14} y={to.y} o={o2l} size={32} weight={700} color={b.c}>
							{b.t}
						</Pin>
					</React.Fragment>
				);
			})}
			<Pin x={960} y={1000} o={ALT ? 0 : o2l} align="c" size={26} font={MONO} color={DIM}>
				brightness = cosine similarity to the letter
			</Pin>
			<Pin x={colTop.x} y={colTop.y - 40} o={t(f, 246, 256) * (1 - t(f, 280, 288))} align="c" size={32} font={MONO} weight={600}>
				<span style={{color: DIRECT}}>0.75 × cos θ</span> + <span style={{color: '#FFD7B5'}}>0.15 × importance</span> + <span style={{color: INK}}>0.10 × recency{ALT ? '' : '(as_of)'}</span>
			</Pin>
			<Pin x={colBot.x} y={colBot.y + 10} o={t(f, 236, 244) * (1 - t(f, 264, 270))} align="c" size={28} color={DIM}>
				{cap('ranked by similarity', 'Ranked by Similarity')}
			</Pin>
			<Pin x={colBot.x} y={colBot.y + 10} o={t(f, 272, 278) * (1 - t(f, 282, 288))} align="c" size={28} weight={700}>
				{cap('ranked by final score', 'Ranked by Final Score')}{ALT ? '' : ' — the weightier memory moves up'}
			</Pin>


			{/* 03 */}
			<Caption f={f} a={292} b={364} idx="03" term="Conditioned Generation" sub="next-token" line="Every next word is conditioned on memories, past letters, crawled era sources and a literature-based prompt." />
			{[
				{t: 'Retrieved memories', d: 'top-5 after re-ranking', c: DIRECT},
				{t: 'Multi-turn memory', d: 'pinned + cosine-picked letters', c: TALK},
				ALT ? {t: 'Chart hits, news, slang, TV & radio', d: "Fin.K.L 'Ruby' #1 / 1998-11-15", c: ERA} : {t: 'Crawled era sources', d: "Fin.K.L 'Ruby' #1 / 1998-11-15", c: ERA},
				{t: ALT ? 'Peer Empathy Prompting' : 'Literature-based prompt', d: 'empathy → shared experience → support', c: INK},
			].map((s: {t: string; t2?: string; d: string; c: string}, i) => {
				const p = sheetP(i);
				return (
					<React.Fragment key={s.t}>
						<Pin x={p.x + 10} y={ALT ? p.y + 8 : p.y - 4} o={o3 * t(f, 296 + i * 5, 306 + i * 5)} size={ALT ? 28 : 26} weight={700} color={s.c}>
							{s.t}
							{s.t2 && (
								<>
									<br />
									{s.t2}
								</>
							)}
						</Pin>
						{false && (
							<Pin x={p.x + 10} y={p.y + (s.t2 ? 32 : 18)} o={o3 * t(f, 300 + i * 5, 310 + i * 5)} size={18} font={MONO} color={DIM}>
								{s.d}
							</Pin>
						)}
					</React.Fragment>
				);
			})}
			{/* attention lines from the token being generated to its sources */}
			<svg width={1920} height={1080} style={{position: 'absolute', left: 0, top: 0}}>
				{TOKS.map((tk, i) => {
					if (tk.src === undefined) return null;
					const k = lin(f, tokAt(i), tokAt(i) + 3) * (1 - lin(f, tokAt(i) + 4, tokAt(i) + 12));
					if (k <= 0.001) return null;
					const a = tokScreen(i);
					const s = sheetP(tk.src);
					const sx = s.x + 300;
					return <path key={i} d={`M ${a.x} ${a.y} C ${a.x - 160} ${a.y}, ${sx + 140} ${s.y}, ${sx} ${s.y}`} stroke={[DIRECT, TALK, ERA, INK][tk.src]} strokeWidth={2} fill="none" opacity={0.85 * k * tokO} />;
				})}
			</svg>
			{TOKS.map((tk, i) => {
				const on = lin(f, tokAt(i), tokAt(i) + 2);
				if (on <= 0) return null;
				const p = tokScreen(i);
				const isCur = i === current && f < tokAt(TOKS.length - 1) + 4;
				const hit = tk.bad ? lin(f, mix(366, 388, (p.y - 300) / 520), mix(366, 388, (p.y - 300) / 520) + 3) : 0;
				const swapped = !!tk.fix && f >= 398;
				const gone = tk.bad && !tk.fix ? purge : 0;
				const glow = swapped ? 1 - lin(f, 412, 422) : 0;
				const color = swapped ? '#B9F5CF' : tk.bad && hit > 0.5 ? BAD : tk.src === 2 ? ERA : INK;
				return (
					<div key={i} style={{position: 'absolute', left: p.x, top: p.y, transform: 'translateY(-50%)', fontFamily: FONT, fontSize: TOK_FS, whiteSpace: 'nowrap', color, opacity: on * tokO * (1 - gone), textDecoration: tk.bad && hit > 0.5 && !swapped ? 'line-through' : 'none', padding: '2px 6px', borderRadius: 6, background: swapped ? `rgba(92,255,154,${0.14 * glow})` : isCur ? '#FFFFFF1A' : 'transparent', boxShadow: swapped ? `0 0 0 1px rgba(92,255,154,${0.6 * glow})` : isCur ? `0 0 0 1px ${INK}55` : 'none'}}>
						{swapped ? [...tk.fix!].slice(0, Math.max(1, Math.ceil(tk.fix!.length * lin(f, 398, 406)))).join('') : tk.s}
					</div>
				);
			})}
			{/* next-token probabilities on one step */}
			{(() => {
				const i = TOKS.findIndex((tk) => tk.s === "'루비'가");
				const o = lin(f, tokAt(i) - 2, tokAt(i)) * (1 - lin(f, tokAt(i) + 8, tokAt(i) + 14));
				if (o <= 0.001) return null;
				const li = lay[i].line;
				const lastI = TOKS.map((_, j) => j).filter((j) => lay[j].line === li).pop()!;
				const e = tokScreen(lastI);
				const p = {x: e.x + tokW(TOKS[lastI].s) + 40, y: e.y - 48};
				const rows = [
					{s: "'루비'가", v: 0.62},
					{s: "'영원한 사랑'이", v: 0.21},
					{s: "'NOW'가", v: 0.05},
				];
				return (
					<div style={{position: 'absolute', left: p.x, top: p.y, opacity: o, fontFamily: MONO, fontSize: 20, color: DIM}}>
						<div style={{fontSize: 16, letterSpacing: 2, marginBottom: 2}}>P(next token)</div>
						{rows.map((r, j) => (
							<div key={j} style={{display: 'flex', alignItems: 'center', gap: 10, marginTop: 4}}>
								<div style={{width: 160 * r.v, height: 8, background: j === 0 ? ERA : '#3A3F46'}} />
								<span style={{color: j === 0 ? ERA : DIM, fontFamily: FONT}}>{r.s}</span>
								<span>{r.v.toFixed(2)}</span>
							</div>
						))}
					</div>
				);
			})()}

			{/* 04 */}
			<Caption f={f} a={366} b={424} idx="04" term="Post-hoc Verification" line="Checked once more after writing, and anything that couldn't exist in 1998 is rewritten." />
			{[
				{i: TOKS.findIndex((tk) => tk.s === '카톡으로'), s: 'anachronism / service did not exist in 1998'},
			].map((b) => {
				const p = tokScreen(b.i);
				const hit = lin(f, mix(366, 388, (p.y - 300) / 520) + 2, mix(366, 388, (p.y - 300) / 520) + 6);
				return (
					<React.Fragment key={b.s}>
						<Pin x={p.x} y={p.y + 40} o={hit * (1 - purge) * tokO} size={22} font={MONO} color={BAD}>
							✕ {ALT ? b.s.split(' / ')[0] : b.s}
						</Pin>
						<Pin x={p.x} y={p.y + 40} o={lin(f, 402, 408) * tokO} size={22} font={MONO} color="#5CFF9A">
							↻ fixed{ALT ? '' : ' / replaced with a medium that existed in 1998'}
						</Pin>
					</React.Fragment>
				);
			})}
			{BAD_LINES.map((ln) => {
				const fx = FIXES[ln];
				if (!fx) return null;
				const y = yOfLine(ln);
				const chars = [...fx.s];
				const k = lin(f, 396, 410);
				const n = Math.floor(chars.length * k);
				const typing = k > 0 && k < 1;
				return (
					<React.Fragment key={ln}>
						<div style={{position: 'absolute', left: X0, top: y, transform: 'translateY(-50%)', fontFamily: FONT, fontSize: TOK_FS, whiteSpace: 'nowrap', color: INK, opacity: tokO * (k > 0 ? 1 : 0), padding: '2px 6px', borderRadius: 6, background: `rgba(92,255,154,${0.1 * (1 - lin(f, 410, 420))})`, boxShadow: `0 0 0 1px rgba(92,255,154,${0.45 * (1 - lin(f, 410, 420))})`}}>
							{chars.slice(0, n).join('')}
							{typing && <span style={{display: 'inline-block', width: 3, height: TOK_FS, background: '#5CFF9A', marginLeft: 2, verticalAlign: 'middle'}} />}
						</div>
						<Pin x={X0 + 6} y={y + 40} o={lin(f, 404, 410) * tokO} size={22} font={MONO} color="#5CFF9A">
							↻ {fx.note}
						</Pin>
					</React.Fragment>
				);
			})}
			<div style={{position: 'absolute', left: 700, width: 1180, top: scanY, height: 3, background: INK, opacity: scanO, boxShadow: `0 0 26px 6px ${INK}55`}} />

			{HIDE_TITLE && (
				<>
					{/* 01 */}
					{ALT ? (
						<>
							<Chip x={90} y={92} o={t(f, 48, 60) * (1 - t(f, 120, 128))} size={40}>{cap('pgvector', 'Pgvector')} (PostgreSQL)</Chip>
							<Chip x={asOfP.x + 24} y={asOfP.y + 52} o={o1} size={26} color={INK}>{cap('temporal pre-filtering', 'Temporal Pre-filtering')}</Chip>
						</>
					) : (
						<>
							<Chip x={asOfP.x + 24} y={asOfP.y - 118} o={o1}>pgvector (PostgreSQL)</Chip>
							<Chip x={asOfP.x + 24} y={asOfP.y - 60} o={o1} size={24} color={INK}>temporal pre-filtering</Chip>
						</>
					)}
					{/* 02 rods */}
					<Chip x={rodP.x + 20} y={rodP.y - 70} o={t(f, 138, 146) * (1 - t(f, 160, 166))} size={46} color={'#FFB07A'}>BGE-M3</Chip>
					{/* 02 sphere */}
					{(() => {
						const p = toScreen(f, new THREE.Vector3(-SPH_R * 0.95, SPH_R * 0.78, 0));
						const o = t(f, 176, 186) * (1 - t(f, 226, 234));
						return (
							<>
								<Chip x={p.x - 20} y={p.y - 30} o={o} align="r">{ALT ? cap('semantic vector search', 'Semantic Vector Search') : 'BGE-M3 / 1,024-d'}</Chip>
								<Chip x={p.x - 20} y={p.y + 34} o={o} size={24} color={INK} align="r">{cap('cosine similarity', 'Cosine Similarity')}</Chip>
							</>
						);
					})()}
					{/* 02 columns */}
					<Chip x={colTop.x} y={colTop.y - 110} o={t(f, 244, 254) * (1 - t(f, 280, 288))} align="c">{cap('hybrid re-ranking', 'Hybrid Re-ranking')}</Chip>
					{/* 03 */}
					<Chip x={ALT ? 1010 : 820} y={250} o={o3 * (1 - t(f, 360, 366))} color={INK} size={28}>{cap('next-token generation', 'Next-token Generation')}</Chip>
					<Chip x={sheetP(2).x + 10} y={sheetP(2).y - (ALT ? 34 : 62)} o={o3 * t(f, 306, 316)} size={ALT ? 20 : 26} color={ERA}>{ALT ? cap('CRAWLED ERA SOURCES', 'Crawled Era Sources') : 'CRAWLED'}</Chip>
					<Chip x={sheetP(3).x + 10} y={sheetP(3).y - (ALT ? 34 : 62)} o={o3 * t(f, 311, 321)} size={ALT ? 20 : 23} color={INK}>{ALT ? cap('LITERATURE-BASED', 'Literature-based') : 'PEER EMPATHY PROMPTING'}</Chip>
					{/* 04 */}
					<Chip x={ALT ? 1010 : 820} y={250} o={t(f, 366, 376) * (1 - t(f, 418, 424))} color={BAD} size={34}>{cap('post-hoc verification', 'Post-hoc Verification')}</Chip>
				</>
			)}
			{/* end */}
			<Pin x={960} y={950} o={t(f, 432, 442)} align="c" size={46} weight={600}>
				Mom at 25, in her own words.
			</Pin>
			<div style={{position: 'absolute', right: 40, bottom: 22, fontFamily: MONO, fontSize: 13, color: '#3E4248'}}>demo family p03 data / source split, cosine values, probabilities and letter text are illustrative</div>
		</AbsoluteFill>
	);
};


const NewRig: React.FC<{f: number}> = ({f}) => {
	const {camera} = useThree();
	const {pos, look} = camNew(f);
	useLayoutEffect(() => {
		camera.position.set(...pos);
		camera.lookAt(...look);
		(camera as THREE.PerspectiveCamera).fov = FOV;
		camera.updateProjectionMatrix();
	});
	return null;
};
const scr = (f: number, p: V3) => {
	const {pos, look} = camNew(f);
	projCam.position.set(...pos);
	projCam.lookAt(...look);
	projCam.updateMatrixWorld();
	projCam.updateProjectionMatrix();
	const v = new THREE.Vector3(...p).project(projCam);
	return {x: (v.x * 0.5 + 0.5) * 1920, y: (-v.y * 0.5 + 0.5) * 1080};
};

const mixC = (a: string, b: string, k: number) => '#' + new THREE.Color(a).lerp(new THREE.Color(b), Math.max(0, Math.min(1, k))).getHexString();
// crisp silhouette so the fax reads in the dark
const FaxEdges: React.FC = () => {
	const a = useMemo(() => new THREE.EdgesGeometry(new THREE.BoxGeometry(5, 1.3, 3)), []);
	const b = useMemo(() => new THREE.EdgesGeometry(new THREE.BoxGeometry(4.4, 0.26, 1.6)), []);
	return (
		<group>
			<lineSegments geometry={a}>
				<lineBasicMaterial color="#9AA6B8" transparent opacity={0.55} />
			</lineSegments>
			<lineSegments geometry={b} position={[0, 0.78, -0.6]}>
				<lineBasicMaterial color="#9AA6B8" transparent opacity={0.45} />
			</lineSegments>
		</group>
	);
};
// dead → alive fax
const DeadFax: React.FC<{f: number; power: number; scan: number; print: number}> = ({f, power, scan, print}) => {
	const body = mixC('#3A3D44', '#B9AC93', power);
	return (
		<group>
			<Box p={[0, 0, 0]} s={[5, 1.3, 3]} color={body} />
			<Box p={[0, 0.78, -0.6]} s={[4.4, 0.26, 1.6]} color={mixC('#202226', '#9C907A', power)} />
			<Box p={[1.7, 0.67, 1.05]} s={[1.0, 0.04, 0.6]} color={mixC('#2C2F35', '#8A7F6B', power)} />
			{Array.from({length: 12}).map((_, i) => (
				<Box key={i} p={[1.35 + (i % 4) * 0.23, 0.7, 0.85 + Math.floor(i / 4) * 0.18]} s={[0.14, 0.05, 0.1]} color={mixC('#363A41', '#E3D9C4', power)} em={power * 0.15} />
			))}
			{/* LCD + LED */}
			<Box p={[1.55, 0.67, 0.38]} s={[1.1, 0.04, 0.3]} color={power > 0 ? '#F0A84E' : '#14161A'} em={power * 1.3} />
			<Box p={[2.3, 0.68, 0.38]} s={[0.08, 0.05, 0.08]} color={power > 0 ? '#FF5A2E' : '#1A1C20'} em={power * 2.5} />
			<Halo p={[2.3, 0.7, 0.38]} r={0.14} color="#FF5A2E" o={0.3 * power} />
			{/* paper slot + scan bar */}
			<Box p={[-0.3, 0.66, 0.55]} s={[3.7, 0.03, 0.12]} color="#0B0C0E" />
			<Box p={[-0.3, 0.69, 0.55]} s={[3.6, 0.05, 0.06]} color="#FFD49A" o={scan} em={2.2} />
			<mesh position={[-0.3, 0.68, 0.55]}>
				<boxGeometry args={[3.9, 0.4, 0.4]} />
				<meshBasicMaterial color="#FFC27A" transparent opacity={0.12 * scan} blending={THREE.AdditiveBlending} depthWrite={false} />
			</mesh>
			{print > 0 && (
				<group position={[-0.3, 0.7 + print * 1.25, 0.2 - print * 0.42]} rotation={[-0.32, 0, 0]}>
					<mesh>
						<planeGeometry args={[3.0, print * 2.6]} />
						<meshStandardMaterial color="#E9DCBE" side={THREE.DoubleSide} emissive="#C9B48A" emissiveIntensity={0.12} roughness={0.9} />
					</mesh>
					{Array.from({length: 11}).map((_, i) => {
						const h = print * 2.6;
						const y = h / 2 - 0.28 - i * 0.2;
						if (y < -h / 2 + 0.05) return null;
						const w = i === 0 ? 0.9 : i === 10 ? 0.7 : 1.9 + random(`pl${i}`) * 0.6;
						const x = i === 10 ? 1.3 - w / 2 : -1.25 + w / 2;
						return (
							<mesh key={i} position={[x, y, 0.004]}>
								<planeGeometry args={[w, 0.045]} />
								<meshBasicMaterial color="#5A4A38" transparent opacity={0.55} side={THREE.DoubleSide} />
							</mesh>
						);
					})}
				</group>
			)}
			{/* dust on the case */}
			{Array.from({length: 140}).map((_, i) => (
				<mesh key={'c' + i} position={[random(`cx${i}`) * 4.8 - 2.4, 0.66 + (random(`cy${i}`) < 0.5 ? 0.13 : 0), random(`cz${i}`) * 2.8 - 1.4]}>
					<sphereGeometry args={[0.012, 5, 3]} />
					<meshBasicMaterial color="#8A8478" transparent opacity={0.5 * (1 - power)} />
				</mesh>
			))}
			{/* floating dust */}
			{Array.from({length: 45}).map((_, i) => (
				<mesh key={i} position={[random(`dx${i}`) * 8 - 4, ((random(`dy${i}`) * 5 - f * 0.006 * (0.4 + random(`ds${i}`)) + 60) % 5) - 0.6, random(`dz${i}`) * 4 - 1.5]}>
					<sphereGeometry args={[0.006 + random(`dr${i}`) * 0.01, 6, 4]} />
					<meshBasicMaterial color={mixC('#9C968A', '#FFD9A6', power)} transparent opacity={0.5 + 0.2 * power} />
				</mesh>
			))}
		</group>
	);
};

// light seeping out of the slot and rising into the hologram
const Beam: React.FC<{f: number}> = ({f}) => {
	const seep = t(f, 26, 50);
	const rise = t(f, 44, 78);
	const out = 1 - t(f, F1 - 6, F1 + 4);
	const g = remap(f);
	const far = f < F0 ? 1 : 1 - t(g, 112, 126);
	const h = Math.max(0.01, (OY - 2.4) * rise);
	if (seep * out <= 0.001) return null;
	return (
		<group>
			<Box p={SLOT} s={[3.6, 0.02, 0.05]} color="#FFE7C4" em={3 * seep} o={seep * out} />
			<Halo p={SLOT} r={0.3} color="#FFE7C4" o={0.18 * seep * out} />
			{[1, 0.55, 0.25].map((w, j) => (
				<mesh key={j} position={[SLOT[0], SLOT[1] + h / 2, SLOT[2]]}>
					<planeGeometry args={[3.6 * (0.6 + w * 0.5), h]} />
					<meshBasicMaterial color="#FFE7C4" transparent opacity={(0.03 + 0.03 * (1 - w)) * rise * out * far} side={THREE.DoubleSide} blending={THREE.AdditiveBlending} depthWrite={false} />
				</mesh>
			))}
			{Array.from({length: 70}).map((_, i) => {
				const ph = (random(`bp${i}`) + f * 0.012 * (0.6 + random(`bv${i}`))) % 1;
				const r = mix(1.6 * random(`br${i}`), 2.2 * random(`br${i}`), ph);
				const a = random(`ba${i}`) * Math.PI * 2;
				return <Dot key={i} p={[SLOT[0] + (random(`bx${i}`) - 0.5) * 3.4 * (1 - ph * 0.3) + Math.cos(a) * 0.05 * r, SLOT[1] + ph * h, SLOT[2] + Math.sin(a) * r * 0.15]} r={0.018} color="#FFE7C4" o={0.8 * rise * out * (1 - ph) * (0.35 + 0.65 * far)} glow={0.2} />;
			})}
		</group>
	);
};

// everything flows back into the fax
const Inflow: React.FC<{f: number}> = ({f}) => {
	if (f < F1 || f > F1 + 40) return null;
	return (
		<group>
			{Array.from({length: 120}).map((_, i) => {
				const d = random(`id${i}`) * 14;
				const k = Math.min(1, Math.max(0, (f - F1 - d) / 22));
				if (k <= 0 || k >= 1) return null;
				const a = random(`ia${i}`) * Math.PI * 2 + k * 2.5;
				const r = (1 - k) * (1.5 + random(`ir${i}`) * 3);
				const col = [DIRECT, SHARED, TALK, ERA, INK][i % 5];
				return <Dot key={i} p={[SLOT[0] + Math.cos(a) * r, SLOT[1] + (1 - k * k) * (1.2 + random(`iy${i}`) * 2.2), SLOT[2] + Math.sin(a) * r * 0.5]} r={0.022} color={col} o={1 - k * 0.6} glow={0.3} />;
			})}
		</group>
	);
};

// Final cut: the letter → 1,024-d vector beat (orig f 174-228) plays 1.6x slower; everything after shifts by SLOW_E
const SLOW_A = 174;
const SLOW_B = 228;
const SLOW_LEN = 86;
export const SLOW_E = SLOW_LEN - (SLOW_B - SLOW_A);
const warp = (v: number) => (v < SLOW_A ? v : v < SLOW_A + SLOW_LEN ? SLOW_A + ((v - SLOW_A) * (SLOW_B - SLOW_A)) / SLOW_LEN : v - SLOW_E);
export const Revive: React.FC<{bare?: boolean; alt?: boolean; slow?: boolean}> = ({bare = false, alt = false, slow = false}) => {
	ALT = alt;
	FINAL = slow;
	TOK_FS = alt ? 32 : 34;
	HIDE_LINE = bare;
	HIDE_TITLE = bare;
	const v = useCurrentFrame();
	const f = slow ? warp(v) : v;
	const {width, height} = useVideoConfig();
	const g = remap(f);
	const showW = f >= F0 && f < F1;
	const xf = xfOf(g);
	const power = t(f, 548, 566);
	const flick = f >= 540 && f < 548 ? (Math.floor(f) % 3 === 0 ? 1 : 0.15) : 0;
	const pw = Math.max(power, flick);
	const lcd = scr(f, [1.55, 0.7, 0.38]);
	const grade = t(f, 536, 572);
	return (
		<AbsoluteFill style={{background: BG}}>
			<ThreeCanvas width={width} height={height} camera={{fov: FOV, position: INTRO_A.pos, near: 0.05, far: 200}}>
				<NewRig f={f} />
				<color attach="background" args={[BG]} />
				<ambientLight intensity={0.45 + pw * 0.35} />
				<directionalLight position={[-5, 6, 4]} intensity={0.9} color="#9DB4D8" />
				<directionalLight position={[4, 8, 6]} intensity={0.6 + pw * 0.5} color={mixC('#FFFFFF', '#FFD2A0', pw)} />
				<pointLight position={[-1.5, 3.2, 3.0]} intensity={pw * 70} color="#FFB062" />
				<pointLight position={[-4, 2, 4]} intensity={14} color={COPPER} />
				<spotLight position={[3, 7, 6]} angle={0.45} penumbra={0.9} intensity={160 * (1 - 0.6 * pw)} color="#A9BEDC" />
				<DeadFax f={f} power={pw} scan={t(f, 562, 570)} print={t(f, 568, 598)} />
				<Beam f={f} />
				{showW && (
					<group position={xf.o} scale={xf.s}>
						<World f={g} />
					</group>
				)}
				<Inflow f={f} />
			</ThreeCanvas>
			{showW && <Overlay f={g} />}
			<Pin x={lcd.x} y={lcd.y - 2} o={power * (1 - t(f, 590, 598))} align="c" size={20} font={MONO} color="#3A1E06" weight={700}>
				RECEIVING  98.11.25
			</Pin>
			{/* period grade: sepia + vignette + grain */}
			<AbsoluteFill style={{background: '#B07A3A', mixBlendMode: 'soft-light', opacity: 0.55 * grade}} />
			<AbsoluteFill style={{background: '#2A1606', mixBlendMode: 'color', opacity: 0.22 * grade}} />
			<AbsoluteFill style={{background: 'radial-gradient(ellipse at 50% 45%, transparent 45%, rgba(10,5,0,0.85) 100%)', opacity: 0.4 + 0.5 * grade}} />
			<svg width={1920} height={1080} style={{position: 'absolute', left: 0, top: 0, opacity: 0.1 + 0.12 * grade, mixBlendMode: 'overlay'}}>
				<filter id="grain">
					<feTurbulence type="fractalNoise" baseFrequency="0.85" numOctaves={2} seed={Math.floor(f)} />
					<feColorMatrix type="saturate" values="0" />
				</filter>
				<rect width="100%" height="100%" filter="url(#grain)" />
			</svg>
			<AbsoluteFill style={{background: '#000', opacity: grade * 0.06 * (random(`fl${Math.floor(f)}`) - 0.3)}} />
			<Pin x={960} y={1010} o={t(f, 574, 588)} align="c" size={44} weight={400} color="#F6E7C9" font={"'Batang', 'Georgia', serif"}>
				<i>Mom at 25, in her own words.</i>
			</Pin>
			<AbsoluteFill style={{background: '#FFC98A', opacity: 0.3 * t(f, 546, 550) * (1 - t(f, 550, 562))}} />
		</AbsoluteFill>
	);
};
```

---

## [요청] (여기만 채워서 보내기)

- 자료: [논문 PDF를 첨부하거나 경로를 적기 / 또는 설명할 시스템을 말로 적기]
- 길이: [예: 15~20초, 비우면 기본값]
- 원하는 점: [예: 모델 구조를 강조, 마지막 자막 문구, 없으면 비우기]
