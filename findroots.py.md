#findroots.py

**Description**: findroots.py uses !mroot from the sosex extension to find all objects specified by the generation and Object Type Name that still have a root associated to them.  You can alternatively specify a specific size to match which will filter down your result sets.

##usage: findroots.py [-h] [--size SIZE] [--verbose] _generation typename_

    generation = Which .net heap do you want to search for the rooted objects
    typename = .NET Object type that you wish to search for being rooted
    --size SIZE = The exact number of bytes the object is using

**Example**:

    0:000> !py scripts/findroots 2 System.Decimal[]
    
    Scanning for rooted objects in Gen=2 for type=System.Decimal[]
    Root found at: 000000794865fde0 having size of 32792
    AppDomain 00000079470ad4e0: GCHandle(Pinned) @ 0000007d92f819f8
    0000007d475238b8[System.Object[]]
    0000007a4755de78[System.Collections.Concurrent.ConcurrentDictionary`2[[System.String, mscorlib],[MyProj.Performance.PerformanceMeasurementGroup, MyProj.Performance]]]
    0000007cc7e91000[System.Collections.Concurrent.ConcurrentDictionary`2+Tables[[System.String, mscorlib],[MyProj.Performance.PerformanceMeasurementGroup, MyProj.Performance]]]
    0000007cc7e90530[System.Collections.Concurrent.ConcurrentDictionary`2+Node[[System.String, mscorlib],[MyProj.Performance.PerformanceMeasurementGroup, MyProj.Performance]][]]
    0000007cc7e90df0[System.Collections.Concurrent.ConcurrentDictionary`2+Node[[System.String, mscorlib],[MyProj.Performance.PerformanceMeasurementGroup, MyProj.Performance]]]
    00000079c8127cd8[MyProj.Performance.PerformanceMeasurementGroup]
    00000079c8127dc8[MyProj.Core.SlidingWindows.SlidingWindowMean`1[[System.Decimal, mscorlib]]]
    00000079c8127e00[System.Collections.Generic.Queue`1[[System.Decimal, mscorlib]]]
    000000794865fde0[System.Decimal[]]