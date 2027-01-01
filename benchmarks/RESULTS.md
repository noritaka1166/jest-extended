# Matcher Benchmark Results

Generated on Node.js `v26.15.1` (`linux-x64`) — 76/76 matchers (79 cases), median of 5 rounds (Small: `N=10, M=5`, Large: `N=500, M=500`).

## Top Optimization Candidates

Matchers with `Large >= 0.5 ms` or `Large / Small >= 100×`:

| Matcher | Category | Small | Large | Large / Small |
| --- | --- | ---: | ---: | ---: |
| `toIncludeSamePartialMembers` | Array / Iterable | 3.99 µs | 5.915 ms | 1482× |
| `toIncludeAllPartialMembers` | Array / Iterable | 3.11 µs | 5.860 ms | 1886× |
| `toContainAllValues (objects)` | Object Values | 15.26 µs | 536.64 µs | 35× |
| `toIncludeSamePartialMembers (in-order)` | Array / Iterable | 1.63 µs | 239.28 µs | 146× |

## Collection, Object, String & Mock Matchers

| Matcher | Category | Small | Large | Large / Small |
| --- | --- | ---: | ---: | ---: |
| `toIncludeSamePartialMembers` | Array / Iterable | 3.99 µs | 5.915 ms | 1482× |
| `toIncludeAllPartialMembers` | Array / Iterable | 3.11 µs | 5.860 ms | 1886× |
| `toContainAllValues (objects)` | Object Values | 15.26 µs | 536.64 µs | 35× |
| `toIncludeSameMembers (objects)` | Array / Iterable | 5.86 µs | 342.19 µs | 58× |
| `toIncludeSamePartialMembers (in-order)` | Array / Iterable | 1.63 µs | 239.28 µs | 146× |
| `toHaveBeenCalledTimesWith` | Mocks | 5.22 µs | 220.99 µs | 42× |
| `jsonMatching` | Strings & JSON | 1.76 µs | 117.10 µs | 67× |
| `toContainAnyValues` | Object Values | 1.28 µs | 84.75 µs | 66× |
| `toContainValues` | Object Values | 1.40 µs | 83.69 µs | 60× |
| `toContainValue` | Object Values | 2.89 µs | 54.34 µs | 19× |
| `toContainAllValues` | Object Values | 1.35 µs | 48.59 µs | 36× |
| `toPartiallyContain` | Array / Iterable | 1.44 µs | 48.18 µs | 33× |
| `toContainAllEntries` | Object Entries | 1.53 µs | 40.52 µs | 26× |
| `toBeOneOf` | Array / Iterable | 1.64 µs | 26.89 µs | 16× |
| `toIncludeSameMembers` | Array / Iterable | 3.14 µs | 26.30 µs | 8× |
| `toContainEntries` | Object Entries | 2.19 µs | 21.90 µs | 10× |
| `toIncludeAnyMembers` | Array / Iterable | 1.19 µs | 17.56 µs | 15× |
| `toContainAllKeys` | Object Keys | 0.53 µs | 17.16 µs | 33× |
| `toIncludeAllMembers` | Array / Iterable | 0.63 µs | 16.63 µs | 26× |
| `toContainAnyEntries` | Object Entries | 1.00 µs | 14.65 µs | 15× |
| `toContainAnyKeys` | Object Keys | 0.28 µs | 12.90 µs | 47× |
| `toEqualIgnoringWhitespace` | Strings & JSON | 0.40 µs | 10.08 µs | 25× |
| `toBeEmptyObject` | Object Misc | 0.09 µs | 5.99 µs | 70× |
| `toContainKeys` | Object Keys | 0.24 µs | 5.09 µs | 21× |
| `toHaveBeenCalledBefore` | Mocks | 0.61 µs | 3.82 µs | 6× |
| `toHaveBeenCalledAfter` | Mocks | 0.47 µs | 3.77 µs | 8× |
| `toHaveThrown` | Mocks | 0.38 µs | 2.56 µs | 7× |
| `toSatisfyAny` | Array / Iterable | 0.21 µs | 2.38 µs | 11× |
| `toBeInRange` | Array / Iterable | 0.20 µs | 1.86 µs | 9× |
| `toSatisfyAll` | Array / Iterable | 0.16 µs | 1.83 µs | 12× |
| `toIncludeRepeated` | Strings & JSON | 0.54 µs | 1.28 µs | 2× |
| `toEqualCaseInsensitive` | Strings & JSON | 0.14 µs | 0.55 µs | 4× |
| `toContainEntry` | Object Entries | 1.87 µs | 0.44 µs | 0× |
| `toBeEmpty` | Array / Iterable | 0.28 µs | 0.11 µs | 0× |
| `toIncludeMultiple` | Strings & JSON | 0.31 µs | 0.09 µs | 0× |
| `toContainKey` | Object Keys | 0.10 µs | 0.02 µs | 0× |
| `toStartWith` | Strings & JSON | 0.07 µs | 0.02 µs | 0× |
| `toBeArrayOfSize` | Array / Iterable | 0.13 µs | 0.02 µs | 0× |
| `toEndWith` | Strings & JSON | 0.07 µs | 0.02 µs | 0× |

## Scalar, Type, Date, Function & Promise Matchers

| Matcher | Category | Small |
| --- | --- | ---: |
| `toChange` | Scalar / Type / Misc | 3.94 µs |
| `toThrowWithMessage` | Scalar / Type / Misc | 2.08 µs |
| `toReject` | Promises | 1.82 µs |
| `toThrowSatisfying` | Scalar / Type / Misc | 1.70 µs |
| `toChangeTo` | Scalar / Type / Misc | 1.56 µs |
| `toHaveBeenCalledExactlyOnceWith` | Mocks | 0.87 µs |
| `toResolve` | Promises | 0.26 µs |
| `toBeBetween` | Scalar / Type / Misc | 0.23 µs |
| `toBeOdd` | Scalar / Type / Misc | 0.17 µs |
| `toBeDateString` | Scalar / Type / Misc | 0.16 µs |
| `toHaveBeenCalledOnce` | Mocks | 0.16 µs |
| `toBeValidDate` | Scalar / Type / Misc | 0.16 µs |
| `toBeAfter` | Scalar / Type / Misc | 0.15 µs |
| `toBeBefore` | Scalar / Type / Misc | 0.13 µs |
| `toBeAfterOrEqualTo` | Scalar / Type / Misc | 0.13 µs |
| `toBeFalse` | Scalar / Type / Misc | 0.12 µs |
| `toBeBeforeOrEqualTo` | Scalar / Type / Misc | 0.11 µs |
| `toBeEven` | Scalar / Type / Misc | 0.11 µs |
| `toSatisfy` | Scalar / Type / Misc | 0.10 µs |
| `toChangeBy` | Scalar / Type / Misc | 0.09 µs |
| `pass` | Scalar / Type / Misc | 0.09 µs |
| `fail` | Scalar / Type / Misc | 0.09 µs |
| `toBePositive` | Scalar / Type / Misc | 0.08 µs |
| `toBeBoolean` | Scalar / Type / Misc | 0.08 µs |
| `toBeTrue` | Scalar / Type / Misc | 0.08 µs |
| `toBeArray` | Scalar / Type / Misc | 0.07 µs |
| `toBeNumber` | Scalar / Type / Misc | 0.06 µs |
| `toBeBigInt` | Scalar / Type / Misc | 0.06 µs |
| `toBeWithin` | Scalar / Type / Misc | 0.06 µs |
| `toBeExtensible` | Scalar / Type / Misc | 0.05 µs |
| `toBeObject` | Scalar / Type / Misc | 0.05 µs |
| `toBeNegative` | Scalar / Type / Misc | 0.05 µs |
| `toBeFrozen` | Scalar / Type / Misc | 0.05 µs |
| `toBeFinite` | Scalar / Type / Misc | 0.05 µs |
| `toBeNil` | Scalar / Type / Misc | 0.04 µs |
| `toBeInteger` | Scalar / Type / Misc | 0.03 µs |
| `toBeString` | Scalar / Type / Misc | 0.03 µs |
| `toBeSealed` | Scalar / Type / Misc | 0.02 µs |
| `toBeFunction` | Scalar / Type / Misc | 0.02 µs |
| `toBeSymbol` | Scalar / Type / Misc | 0.02 µs |
