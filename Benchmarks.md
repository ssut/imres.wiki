```sh
goos: darwin
goarch: arm64
pkg: github.com/ssut/imres
BenchmarkCustomImageDimensions/1200x1800_portrait.jpg-10         	 3540358	       313.7 ns/op	     624 B/op	      15 allocs/op
BenchmarkCustomImageDimensions/1204x800_10bpc_yuv420.avif-10     	  560110	      2179 ns/op	     104 B/op	       4 allocs/op
BenchmarkCustomImageDimensions/16383x16383_vp8_white_rgba.webp-10         	27104554	        47.45 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/1800x1200_landscape.jpg-10                 	 3653284	       314.5 ns/op	     624 B/op	      15 allocs/op
BenchmarkCustomImageDimensions/320x240.gif-10                             	29033427	        43.81 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/386x395_vp8l_loseless.webp-10              	26686706	        45.32 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/386x395_vp8x_lossy_alpha.webp-10           	25044501	        45.50 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/400x400_vp8x_animated_webp_rgba.webp-10    	26843410	        46.49 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/550x368.jpg-10                             	 6025730	       200.2 ns/op	     400 B/op	      10 allocs/op
BenchmarkCustomImageDimensions/550x368_rgb.png-10                         	28399845	        41.46 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/990x1050_vp8x_animated_webp_rgba.webp-10   	26801617	        45.08 ns/op	      80 B/op	       2 allocs/op
BenchmarkStandardImageDimensions/1200x1800_portrait.jpg-10                	  720230	      1538 ns/op	   17808 B/op	       4 allocs/op
--- FAIL: BenchmarkStandardImageDimensions/1204x800_10bpc_yuv420.avif
    benchmark_test.go:71: failed to decode config for file 1204x800_10bpc_yuv420.avif: image: unknown format
BenchmarkStandardImageDimensions/16383x16383_vp8_white_rgba.webp-10       	 1315052	       909.4 ns/op	    7792 B/op	       8 allocs/op
BenchmarkStandardImageDimensions/1800x1200_landscape.jpg-10               	  816099	      1547 ns/op	   17808 B/op	       4 allocs/op
BenchmarkStandardImageDimensions/320x240.gif-10                           	 1354712	       884.9 ns/op	    5872 B/op	      23 allocs/op
BenchmarkStandardImageDimensions/386x395_vp8l_loseless.webp-10            	 1000000	      1074 ns/op	    8552 B/op	      10 allocs/op
BenchmarkStandardImageDimensions/386x395_vp8x_lossy_alpha.webp-10         	 1955749	       575.1 ns/op	    4336 B/op	       7 allocs/op
BenchmarkStandardImageDimensions/400x400_vp8x_animated_webp_rgba.webp-10  	 2095843	       569.3 ns/op	    4336 B/op	       7 allocs/op
BenchmarkStandardImageDimensions/550x368.jpg-10                           	  840223	      1469 ns/op	   17808 B/op	       4 allocs/op
BenchmarkStandardImageDimensions/550x368_rgb.png-10                       	 1757239	       690.5 ns/op	    5280 B/op	       5 allocs/op
BenchmarkStandardImageDimensions/990x1050_vp8x_animated_webp_rgba.webp-10 	 2049736	       576.2 ns/op	    4336 B/op	       7 allocs/op
--- FAIL: BenchmarkStandardImageDimensions
FAIL
exit status 1
FAIL	github.com/ssut/imres	30.818s
```