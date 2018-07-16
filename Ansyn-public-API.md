# Ansyn API

Ansyn as component exposes the following methods:

## Layout

### changeWindowLayout(windowLayout: IWindowLayout)
Controls the appearance of the component. 

```typescript
export interface IWindowLayout {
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

export const layoutOptions = new Map<LayoutKey, IMapsLayout>([
	['layout1', { id: 'layout1', mapsCount: 1 }],
	['layout2', { id: 'layout2', mapsCount: 2 }],
	['layout3', { id: 'layout3', mapsCount: 2 }],
	['layout4', { id: 'layout4', mapsCount: 3 }],
	['layout5', { id: 'layout5', mapsCount: 3 }],
	['layout6', { id: 'layout6', mapsCount: 4 }]
]);
```

## Shadow mouse
### getShadowMouse(cb: PushManager<Point>)

Subscribes to shadow mouse location event updates.

Usage example:
```typescript
api.getShadowMouse(pointerMove$ => pointerMove$.subscribe(point => console.log(point)))
```

### stopShadowMouse()

Unsubscribes from shadow mouse location event updates.

### setOutSourceMouseShadow(coordinates: [number, number])

Sets a shadow mouse location in the component.

## Position

### goToPosition(position: Array<number>)

Receives a position in EPSG:4326 and flies to the given location.

### mapPosition$: PushManager<Point>

Pushes position updates in EPSG:4326.

Usage Example: 
```typescript
api..mapPosition$.subscribe(position => {
    const pos = JSON.stringify(position.payload.position.projectedState.center);
    console.log(position)
});
```

## Overlays display

### loadDefaultCase()
Loads the default case.

### displayOverLay(overlay: IOverlay)

Displays an overlay on the active map.

### setOverlays(overlays: IOverlay[])

Sets overlays in the timeline.

```typescript
export class IOverlay {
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