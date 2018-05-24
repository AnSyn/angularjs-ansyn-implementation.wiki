# Ansyn API

Ansyn as component exposes the following methods:

## Layout

### changeWindowLayout(windowLayout: WindowLayout)
Controls the appearance of the component. 

```typescript
export interface WindowLayout {
	menu: boolean,
	statusBar: boolean,
	timeLine: boolean,
	contextSun: boolean,
	toolsOverMenu: boolean
}
```

### changeMapLayout(layout: LayoutKey)
Controls the maps layout.

```typescript
export type LayoutKey = 'layout1' | 'layout2' | 'layout3' | 'layout4' | 'layout5' | 'layout6';

export const layoutOptions = new Map<LayoutKey, MapsLayout>([
	['layout1', { id: 'layout1', mapsCount: 1 }],
	['layout2', { id: 'layout2', mapsCount: 2 }],
	['layout3', { id: 'layout3', mapsCount: 2 }],
	['layout4', { id: 'layout4', mapsCount: 3 }],
	['layout5', { id: 'layout5', mapsCount: 3 }],
	['layout6', { id: 'layout6', mapsCount: 4 }]
]);
```

## Shadow mouse
### getShadowMouse(cb)

### stopShadowMouse()

### setOutSourceMouseShadow(coordinates: [number, number])

## goToPosition(position: Array<number>)
Receives a position in EPSG:4326 and flies to the given location.


# loadDefaultCase()


# displayOverLay(overlay: Overlay)
```typescript
export class Overlay {
	id: string;
	footprint?: any;
	sensorType?: string;
	sensorName?: string;
	channel?: string;
	bestResolution?: number;
	isStereo?: boolean;
	name: string;
	imageUrl?: string;
	thumbnailUrl?: string;
	photoTime: string;
	date: Date;
	azimuth: number; // radians
	approximateTransform?: any;
	csmState?: string;
	sourceType?: string;
	isGeoRegistered: boolean;
}
```