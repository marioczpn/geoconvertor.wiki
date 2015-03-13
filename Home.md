# Simple explanation of how GEOConvertor works.

= Introduction =

The *GEOConvertor API* converts your coordinates (two points of latitude
and longitude) using geodesic calcs using two datums SAD69 and WGS-84.

==Pre-requisites==

- Java Runtime Environment Version 5.0 +

==Feature==

GEOConvertor contains the following features: 

 * Decimal Coordinate to UTM.
 * DMS (Degrees, Minutes, Seconds) to Decimal Degree. 
 * Decimal Degree to DMS (Degrees, Minutes, Seconds). 
 * Calculate Flattening the earth.

== First Step ==

Adding the *geoconvertor-v0.x* to the project.

After import:

{{{
import org.geoconvertor.datum.Datum;
import org.geoconvertor.utm.GEOConvertor;
}}}

Construct an object:

{{{
GEOConvertor gcv = new GEOConvertor();
}}}

*Choose an type conversion:

   # Method *geoToUTM()* transform _Decimal Coordinate *to* UTM_ 

     *.geoToUTM(*decimal_latitude_, decimal_longitude_, _datum_, _central_meridian_*);*
   # Method *decToDMS()* transform _Decimal Coordinate *to* Decimal Degree to DMS (Degrees, Minutes, Seconds)_ 

    *.decToDMS(*decimal_coordinate*);*
     -param -> decimal_coordinate refer _decimal_latitude_ or _decimal_longitude_
   # Method *dmsToDec()* transform _DMS to Decimal Coordinate_

     *.dmsToDec(*_dms_coordinate*_);*
     -param -> dms_coordinate refer _dms_latitude_ or _dms_longitude_

== Java Example ==

{{{
import org.geoconvertor.datum.Datum;
import org.geoconvertor.utm.GEOConvertor;

public class Main {

	public static void main(String[] args) {

		GEOConvertor gcv = new GEOConvertor();

		System.out.println("----------SAD6984-------------------------");
		System.out.println(gcv.geoToUTM(21.88684199, 47.30414058, Datum.SAD69, 45));

		System.out.println("----------WGS84-------------------------");
		System.out.println(gcv.geoToUTM(21.88684199, 47.30414058, Datum.WGS84, 45));

		//Decimal Coordinate to DMS
		System.out.println("Degrees/Minutes/Second: " + coord.decToDMS(21.88684199));

		//DMS to Decimal Coordinate. (Not use special char).
		System.out.println("Decimal Convert: " + gcv.dmsToDEC(215392.631));


	}

}

}}}

== Conversion Formulas ==

Formula to calculate: http://code.google.com/p/geoconvertor/downloads/detail?name=GEOConvertor_geodesic_calc_eng.pdf