## success :: a -> RemoteData e a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const success: RemoteData<any, string> = remoteData.success('foo')
````

## failure :: e -> RemoteData e a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const failure: RemoteData<string, any> = remoteData.failure('foo')
```

## loading :: () -> RemoteData e a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const loading: RemoteData<any, any> = remoteData.loading()
```

## notAsked :: () -> RemoteData e a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const notAsked: RemoteData<any, any> = remoteData.notAsked()
```

## of :: a -> RemoteData e a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const success: RemoteData<any, string> = remoteData.of('foo')
````

## fromNullable :: a -> RemoteData e a
```javascript
import { remoteData } from '@sbizeul/fp-flow'
// someUnsafeValue: string

const safe: RemoteData<any, string> = maybe.fromNullable(someUnsafeValue)

assert(someUnsafeValue === null) // true
assert(safe === remoteData.notAsked()) // true
```

## fromEither :: Either e a -> RemoteData e a
```javascript
import { remoteData, either } from '@sbizeul/fp-flow'

const success: RemoteData<any, string> = remoteData.fromEither(either.right('foo'))

const failure: RemoteData<string, any> = remoteData.fromEither(either.left('bar'))
```

## toEither :: RemoteData e a -> (() -> e) -> Either e a
```javascript
import { remoteData, either } from '@sbizeul/fp-flow'

const fallback = () => 'baz'

remoteData.toEither(remoteData.success('foo'), fallback) // Right string

remoteData.toEither(remoteData.failure('bar'), fallback) // Left string

remoteData.toEither(remoteData.notAsked(), fallback) // Left ()

remoteData.toEither(remoteData.loading(), fallback) // Left ()
```

## fromMaybe :: Maybe a -> RemoteData e a
```javascript
import { remoteData, maybe } from '@sbizeul/fp-flow'

const success: RemoteData<any, string> = remoteData.fromMaybe(maybe.just('foo'))

const notAsked = remoteData.fromMaybe(maybe.nothing())

assert(notAsked === remoteData.notAsked())
```

## toMaybe :: RemoteData e a -> Maybe a
```javascript
import { remoteData, maybe } from '@sbizeul/fp-flow'

remoteData.toMaybe(remoteData.success('foo')) // Just string

remoteData.toMaybe(remoteData.failure('bar')) // Nothing

remoteData.toMaybe(remoteData.notAsked()) // Nothing

remoteData.toEither(remoteData.loading()) // Nothing
```

## map :: (a -> b) -> RemoteData e a -> RemoteData e b
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const x: RemoteData<any, number> = remoteData.map(x => x * 2, remoteData.of(5))
```

## mapLeft :: (e -> f) -> RemoteData e a -> RemoteData f a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const x: RemoteData<number, any> = remoteData.mapLeft(x => x * 2, remoteData.failure(5))
```

## chain :: (a -> RemoteData e a) -> RemoteData e a -> RemoteData e b
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const x: RemoteData<any, string> = remoteData.chain(x => remoteData.success(x.toString()), maybe.of(2))
```

## flatMap :: (a -> RemoteData e a) -> RemoteData e a -> RemoteData e b
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const x: RemoteData<any, string> = remoteData.flatMap(x => remoteData.success(x.toString()), maybe.of(2))
```

## bind :: (a -> RemoteData e a) -> RemoteData e a -> RemoteData e b
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const x: RemoteData<any, string> = remoteData.bind(x => remoteData.success(x.toString()), maybe.of(2))
```

## ap :: RemoteData e (a -> b) -> RemoteData e a -> RemoteData e b
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const x: RemoteData<any, number> = remoteData.ap(remoteData.success(x => x * 2), remoteData.of(2))
```

## isSuccess :: RemoteData e a -> Bool
```javascript
import { remoteData } from '@sbizeul/fp-flow'

remoteData.isSuccess(remoteData.of(2)) // true
```

## isFailure :: RemoteData e a -> Bool
```javascript
import { remoteData } from '@sbizeul/fp-flow'

remoteData.isFailure(remoteData.failure(2)) // true
```

## isLoading :: RemoteData e a -> Bool
```javascript
import { remoteData } from '@sbizeul/fp-flow'

remoteData.isLoading(remoteData.loading()) // true
```

## isNotAsked :: RemoteData e a -> Bool
```javascript
import { remoteData } from '@sbizeul/fp-flow'

remoteData.isNotAsked(remoteData.notAsked()) // true
```

## get :: RemoteData e a -> a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

const x: number = remoteData.get(remoteData.of(2)) // 2

remoteData.get(remoteData.loading()) // Throws

remoteData.get(remoteData.notAsked()) // Throws

remoteData.get(remoteData.failure('foo')) // Throws
```

## getOrElse :: (() -> a) -> a
```javascript
import { remoteData } from '@sbizeul/fp-flow'

remoteData.getOrElse(() => 0, remoteData.of(2)) // 2

remoteData.getOrElse(() => 0, remoteData.loading()) // 0

remoteData.getOrElse(() => 0, remoteData.notAsked()) // 0

remoteData.getOrElse(() => 0, remoteData.failure(5)) // 0
```