#Part1#
Download the arcrelease package from https://bitbucket.org/chchrsc/kealib/downloads

#part2#
Installing KEA driver for ArcMap 10.0 and 10.1
----------------------------------------------

1. Create a 'gdalplugins' directory under the 'bin' directory if it does not already exist.

2. For Arc 10.0 copy Arc100\libkea.dll into the bin directory of your Arc install and copy the contents of the 'Arc100\gdalplugins' subdirectory of this zip file into the newly created gdalplugins directory.

3. For Arc 10.1 copy Arc101\libkea.dll into the bin directory of your Arc install and copy the contents of the 'Arc101\gdalplugins' subdirectory of this zip file into the newly created gdalplugins directory.

4. Edit bin/RasterFormats.dat and add the line:

        <e on="y" nm="KEA" ex="*.kea" et="KEA" at="0x27" />
    
    at the bottom of the section that has a number of lines looking similar
    
5. Restart Arc and you should be all go
