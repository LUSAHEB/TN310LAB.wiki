We succeed up to step no three but we fail to produce output using MATLAB because once we enter
MATLAB SCRIPT AS specified we receive error as escribed here under:

>> fid =fopen ('httpp.txt');
>> C = textscan(fid, '%d %f %s %s %s %d %*[^\n]', 'headerLines', 1);
Error using textscan
Invalid file identifier.  Use fopen to generate a valid file identifier.