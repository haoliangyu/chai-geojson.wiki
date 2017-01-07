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

Sets the `geomArea` flag later used as a chain precursor to a value comparison for the spatial area in square meters.

``` javascript
expect(geojson).to.have.area.equal(500);
expect(geojson).to.have.area.above(250);
```

* [ ] **.areaOf(value, precision)**

* @param *{Number}* value expected area value
* @param *{Number}* [precision=0] difference tolerance in percentage of the geometry area

Asserts that the area of polygon feature/geometry has the expected value.

``` javascript
expect(geojson).to.have.areaOf(250, 0.05);
```

* [ ] **.length**

* @param *{GeoJSON}* linestring feature/geometry

Sets the `geomLength` flag later used as a chain precursor to a value comparison for the spatial length in meters.

``` javascript
expect(geojson).to.have.length.equal(500);
expect(geojson).to.have.length.above(250);
```

* [ ] **.lengthOf(value, precision)**

* @param *{Number}* value expected length value
* @param *{Number}* [precision=0] difference tolerance in percentage of the geometry length

Asserts that the length of linestring feature/geometry has the expected value.

``` javascript
expect(geojson).to.have.lengthOf(250, 0.01);
```

* [ ] **.equal(value, precision)**

* @param *{Number}* value expected value in meters for length or in square meters for square meters
* @param *{Number}* [precision=0] difference tolerance in percentage of the expected value

The `equal` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is equal to the expected value.

``` javascript
expect(geojson).to.have.area.equal(500);
expect(geojson).to.have.length.equal(250, 0.05);
```

* [ ] **.above(value)**

* @param *{Number}* value expected value in meters for length or in square meter for area

The `above` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is above the given value.

``` javascript
expect(geojson).to.have.area.above(500);
expect(geojson).to.have.length.above(250);
```

* [ ] **.below(value)**

* @param *{Number}* value expected value in meters for length or in square meters for area

The `above` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is below the given value.

``` javascript
expect(geojson).to.have.area.below(500);
expect(geojson).to.have.length.below(250);
```

* [ ] **.within(lower, upper)**

* @param *{Number}* lower  expected lower bound of input value
* @param *{Number}* upper  expected upper bound of input value

The `within` assertion can be used to assert whether the `geomLength` or `geomArea` of a geojson feature/geometry is within the given range.

``` javascript
expect(geojson).to.have.area.within(500, 800);
expect(geojson).to.have.length.within(250, 300);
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

