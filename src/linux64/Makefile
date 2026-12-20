# Makefile for Linux

EXE       = prst
LIB_GWNUM = ../../framework/gwnum/linux64/gwnum.a

COMPOBJS_COMMON = md5.o arithmetic.o arith_gwnum.o arith_ref.o group.o giant.o lucas.o config.o inputnum.o integer.o logging.o file.o container.o task.o exp.o fermat.o order.o pocklington.o lucasmul.o morrison.o proof.o testing.o support.o batch.o abc_parser.o
COMPOBJS   = $(COMPOBJS_COMMON) prst.o

# Opt-in CPU reference DWT arithmetic ("make dwtref"), not part of the default build
DWTREF_EXE  = prst-dwtref
DWTREF_OBJS = dwt_layout.o arith_dwtref.o

# Opt-in differential test of dwtref against GMP and gwnum ("make dwt-test")
DWTTEST_EXE  = test_dwt
DWTTEST_OBJS = test_dwt.o arithmetic.o arith_gwnum.o arith_ref.o giant.o integer.o

# Opt-in CUDA arithmetic ("make cuda"), not part of the default build.
# cudart is linked statically and cuFFT is loaded at run time with dlopen (libcufft.so.12, a static
# cuFFT adds about 250 MB), so prst-cuda starts and runs the CPU arithmetics on machines without
# a GPU or the CUDA libraries. glibc is linked dynamically (cudart loads libcuda.so.1 with dlopen),
# libstdc++, libgcc and GMP statically.
CUDA_PATH ?= /usr/local/cuda
NVCC       = $(CUDA_PATH)/bin/nvcc
CUDA_ARCH ?= -gencode arch=compute_86,code=sm_86 -gencode arch=compute_75,code=compute_75
NVCCFLAGS  = -O2 -std=c++17 $(CUDA_ARCH) -Xcompiler -Wall
CUDA_EXE   = prst-cuda
CUDA_OBJS  = dwt_layout.o arith_cuda.o dwt_kernels.o fft_cufft.o
CUDA_LIBS  = -no-pie -static-libstdc++ -static-libgcc -L$(CUDA_PATH)/lib64 -lcudart_static -Wl,-Bstatic -lgmp -Wl,-Bdynamic -ldl -lrt -lpthread -lm
CUDA_DIR   = ../../framework/arithmetic/cuda

# Opt-in differential test of the cuda arithmetic against GMP, dwtref and gwnum ("make cuda-test")
CUDATEST_EXE  = test_cuda
CUDATEST_OBJS = test_cuda.o arithmetic.o arith_gwnum.o arith_ref.o giant.o integer.o arith_dwtref.o dwt_layout.o arith_cuda.o dwt_kernels.o fft_cufft.o

# Source directories

VPATH     = ..:../../framework:../../framework/arithmetic

# insert proper dummy file to get _GWDATA data segment aligned
# on a 32 byte boundary.  Use proper dummyNN.o to do the alignment

DUMMY2 = ../../framework/gwnum/linux64/gwnum.ld
LIBS2  = -lm -lpthread -lstdc++ -lgmp -static

CC  = gcc
CXX = g++
CFLAGS   = -I.. -I../../framework/gwnum                                                -DGMP -DX86_64 -O2 -std=c99     -Wall -Wextra
CXXFLAGS = -I.. -I../../framework -I../../framework/arithmetic -I../../framework/gwnum -DGMP -DX86_64 -O2 -std=gnu++17 -Wall -Wextra
# the code is too noisy for all warnings
CXXFLAGS += -Wno-sign-compare -Wno-unused-parameter

#########################################################################

all: $(EXE)

$(EXE): $(COMPOBJS)
	$(CC) -o $@ $(COMPOBJS) $(LIB_GWNUM) $(DUMMY2) $(LIBS2)

dwtref: $(DWTREF_EXE)

$(DWTREF_EXE): $(COMPOBJS) $(DWTREF_OBJS)
	$(CC) -o $@ $(COMPOBJS) $(DWTREF_OBJS) $(LIB_GWNUM) $(DUMMY2) $(LIBS2)

$(DWTREF_OBJS): CXXFLAGS += -DARITH_DWT_REF

dwt-test: $(DWTTEST_EXE)

$(DWTTEST_EXE): $(DWTTEST_OBJS) $(DWTREF_OBJS)
	$(CC) -o $@ $(DWTTEST_OBJS) $(DWTREF_OBJS) $(LIB_GWNUM) $(DUMMY2) $(LIBS2)

test_dwt.o: ../../framework/arithmetic/test/test_dwt.cpp
	$(CXX) $(CXXFLAGS) -DARITH_DWT_REF -c -o $@ $<

cuda: $(CUDA_EXE)

$(CUDA_EXE): $(COMPOBJS) $(CUDA_OBJS)
	$(CXX) -o $@ $(COMPOBJS) $(CUDA_OBJS) $(LIB_GWNUM) $(DUMMY2) $(CUDA_LIBS)

arith_cuda.o: CXXFLAGS += -DARITH_CUDA
arith_cuda.o: $(CUDA_DIR)/dwt_engine.h

dwt_kernels.o: $(CUDA_DIR)/dwt_kernels.cu $(CUDA_DIR)/dwt_engine.h
	$(NVCC) $(NVCCFLAGS) -c -o $@ $<

fft_cufft.o: $(CUDA_DIR)/fft_cufft.cu $(CUDA_DIR)/dwt_engine.h
	$(NVCC) $(NVCCFLAGS) -c -o $@ $<

cuda-test: $(CUDATEST_EXE)

$(CUDATEST_EXE): $(CUDATEST_OBJS)
	$(CXX) -o $@ $(CUDATEST_OBJS) $(LIB_GWNUM) $(DUMMY2) $(CUDA_LIBS)

test_cuda.o: ../../framework/arithmetic/test/test_dwt.cpp $(CUDA_DIR)/dwt_engine.h
	$(CXX) $(CXXFLAGS) -DARITH_DWT_REF -DARITH_CUDA -c -o $@ $<

.PHONY: all dwtref dwt-test cuda cuda-test clean

clean:
	rm -f $(EXE) $(COMPOBJS) $(DWTREF_EXE) $(DWTREF_OBJS) $(DWTTEST_EXE) test_dwt.o $(CUDA_EXE) $(CUDA_OBJS) $(CUDATEST_EXE) test_cuda.o
