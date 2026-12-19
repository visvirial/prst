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

.PHONY: all dwtref dwt-test clean

clean:
	rm -f $(EXE) $(COMPOBJS) $(DWTREF_EXE) $(DWTREF_OBJS) $(DWTTEST_EXE) test_dwt.o
