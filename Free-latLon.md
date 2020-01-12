Inverse of PostGIS's  [ST_AsLatLonText()](https://postgis.net/docs/ST_AsLatLonText.html) function. To express generic Geo URI's, solving by *latlon_str2float* function.

```sql
CREATE or replace FUNCTION strdeg_to_floatdec(p_free_deg text) RETURNS float AS $f$
  SELECT deg + (min / 60.0) + (sec / 3600)
  FROM (
        SELECT COALESCE(replace(x[1],',','.')::float,0.0) deg, 
               COALESCE(replace(x[2],',','.')::float,0.0) min,
               COALESCE(replace(x[3],',','.')::float,0.0) sec
	FROM regexp_match(
           p_free_deg, 
           '(\-?\d+(?:[\.,]\d*)?)\s*[°o]?(?:\s*(\d+)\s*\u0027)?(?:\s*(\d+(?:[\.,]\d*)?)\s*(?:"|\u0027\u0027))?'
         ) t0(x)
  ) t1
$f$ LANGUAGE SQL IMMUTABLE; -- Examples: E'24° 44\' 10.99"' or '-12.3' or '1,2'.

CREATE or replace FUNCTION latlon_signal(p_value float, p_letter text DEFAULT NULL) RETURNS float AS $f$
  SELECT CASE 
      WHEN p_letter IS NULL OR upper(p_letter) IN ('N','E','L') THEN p_value 
      ELSE -p_value 
      END
$f$ LANGUAGE SQL IMMUTABLE;

CREATE or replace FUNCTION latlon_str2float(p_free_degs text) RETURNS float[] AS $f$
  SELECT CASE
      WHEN x[1] IS NOT NULL THEN array[  
         latlon_signal( strdeg_to_floatdec(x[1]), x[2] ),
         latlon_signal( strdeg_to_floatdec(x[3]), x[4] )
         ]
      WHEN x[5] IS NOT NULL THEN  array[strdeg_to_floatdec(x[5]), strdeg_to_floatdec(x[6])]
      WHEN x[7] IS NOT NULL THEN  array[strdeg_to_floatdec(x[7]), strdeg_to_floatdec(x[8])]
      ELSE array[NULL::float,NULL::float] -- compatible with above that can result in [x,null] or [null,x] on error.
      END
  FROM regexp_match(p_free_degs, '^\s*(?:(?:([^A-Z]+)([NS])[,;\s]*([^A-Z]+)([EWLO]))|(?:([^,;]+),([^,;]+))|(?:([^;]+);([^;]+)))\s*$', 'i') t0(x)
$f$ LANGUAGE SQL IMMUTABLE; -- Examples: E'24° 44\' 10.99 S 55°W"' or '-12,55.1' or '1,1;2,2' or E'24°44\'1.9S,55°N"'
```

See also [C lang implementatin](https://github.com/dbaston/parse_dms/issues/1) and PostGIS queue.
