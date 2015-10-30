void cv::merge 	( 	const Mat *  	mv,
		size_t  	count,
		OutputArray  	dst 
	) 		

Creates one multichannel array out of several single-channel ones.

The functions merge merge several arrays to make a single multi-channel array. That is, each element of the output array will be a concatenation of the elements of the input arrays, where elements of i-th input array are treated as mv[i].channels()-element vectors.

The function split does the reverse operation. If you need to shuffle channels in some other advanced way, use mixChannels .

Parameters
    mv	input array of matrices to be merged; all the matrices in mv must have the same size and the same depth.
    count	number of input matrices when mv is a plain C array; it must be greater than zero.
    dst	output array of the same size and the same depth as mv[0]; The number of channels will be the total number of channels in the matrix array.

See also
    mixChannels, split, Mat::reshape 

Examples:
    distrans.cpp.

