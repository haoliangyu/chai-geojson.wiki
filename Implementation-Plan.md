This is a list of APIs to implement.

**ONLY** checked APIs are implemented. All the others are just planed and subject to change.

## Type Assertion

* [x] **.a(type)** (v0.1.0)

* @Param *{String}* type 

The `a` assertion can be used to assert a geojson object’s type and validate its geometry coordinates.

``` javascript
expect(geojson).to.be.a('FeatureCollection');
expect(geojson).to.be.a('Feature');
expect(geojson).not.to.be.a('Point');
```

## Spatial Property

* [ ] **.area**

* @param *{GeoJSON}* polygon feature/geometry

Sets the `geomArea` flag later used as a chain precursor to a value comparison for the spatial area.

``` javascript
expect(geojson).to.have.area.equal(500);
expect(geojson).to.have.area.above(250, 'm');
```

* [ ] **.areaOf(value, unit, precision)**

* @param *{Number}* value expected area value
* @param *{String}* [unit='m'] area unit. Default to be `m` (meter) and could be `km` / `ft`.
* @param *{Number}* [precision=0.01] comparison precision. Default to be 0.01.

Asserts that the area of polygon feature/geometry has the expected value.

``` javascript
expect(geojson).to.have.area.equal(500);
expect(geojson).to.have.area.above(250, 'm');
```

* [ ] **.length**

* @param *{GeoJSON}* linestring feature/geometry

Sets the `geomLength` flag later used as a chain precursor to a value comparison for the spatial length.

``` javascript
expect(geojson).to.have.length.equal(500, 'km');
expect(geojson).to.have.length.above(250, 'm');
```

* [ ] **.lengthOf(value, unit, precision)**

* @param *{Number}* value expected length value
* @param *{String}* [unit='m'] area unit. Default to be `m` (meter) and could be `km` / `ft`.
* @param *{Number}* [precision=0.01] comparison precision. Default to be 0.01.

Asserts that the length of linestring feature/geometry has the expected value.

``` javascript
expect(geojson).to.have.length.equal(500);
expect(geojson).to.have.length.above(250, 'm');
```

* [ ] **.equal(value, unit, precision)**

* @param *{Number}* value expected value
* @param *{String}* [unit='m'] area unit. Default to be `m` (meter) and could be `km` / `ft`.
* @param *{Number}* [precision=0.01] comparison precision. Default to be 0.01.

The `equal` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is equal to the expected value.

``` javascript
expect(geojson).to.have.area.equal(500);
expect(geojson).to.have.length.equal(250, 'm');
```

* [ ] **.above(value, unit)**

* @param *{Number}* value expected value
* @param *{String}* [unit='m'] area unit. Default to be `m` (meter) and could be `km` / `ft`.

The `above` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is above the given value.

``` javascript
expect(geojson).to.have.area.above(500);
expect(geojson).to.have.length.above(250, 'm');
```

* [ ] **.below(value, unit)**

* @param *{Number}* value expected value
* @param *{String}* [unit='m'] area unit. Default to be `m` (meter) and could be `km` / `ft`.

The `above` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is below the given value.

``` javascript
expect(geojson).to.have.area.below(500);
expect(geojson).to.have.length.below(250, 'm');
```

* [ ] **.within(start, finish, unit)**

* @param *{Number}* start
* @param *{Number}* finish
* @param *{String}* [unit='m'] area unit. Default to be `m` (meter) and could be `km` / `ft`.

The `within` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is within the given range.

``` javascript
expect(geojson).to.have.area.within(500, 800);
expect(geojson).to.have.length.within(250, 300, 'm');
```

## Spatial Relationship

* [ ] **.wihtin(polygon)**

* @param *{GeoJSON}* polygon

The `within` assertion can be used to assert weather a GeoJSON feature/geometry is within the given GeoJSON feature/geometry.

``` javascript
expect(geojson).to.be.within(bbox);
expect(geojson).not.to.be.within(bbox);
```

* [ ] **.outside(polygon)**

* @param *{GeoJSON}* polygon

The `within` assertion can be used to assert weather a GeoJSON feature/geometry is outside the given GeoJSON feature/geometry.

``` javascript
expect(geojson).to.be.outside(bbox);
expect(geojson).not.to.be.outside(bbox);
```

* [ ] **.intersect(geojson)**

* @param *{GeoJSON}* geojson feature/geometry

The `intersect` assertion can be used to assert weather a GeoJSON feature/geometry intersects the given GeoJSON feature/geometry.

``` javascript
expect(geojson).to.intersect(bbox);
expect(geojson).not.to.intersect(bbox);
```

* [ ] **.equal(geojson, precision)**

* @param *{GeoJSON}* geojson
* @param *{Number}*  [precision=6]

The `equal` assertion can be used to assert weather a GeoJSON is spatially equal to the given GeoJSON. The user can specify the desired lat/lng precision for comparison and the default is 6.

``` javascript
expect(pointA).to.equal(pointB);
expect(pointA).not.to.equal(pointB, 3);
```

