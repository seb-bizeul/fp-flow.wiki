## nothing :: () -> Maybe ()
```javascript
import { maybe } from '@sbizeul/fp-flow'

const nothing = maybe.nothing()
````

## just :: a -> Maybe a
```javascript
import { maybe } from '@sbizeul/fp-flow'

const just: Maybe<string> = maybe.just('foo')
```

## of :: a -> Maybe a
```javascript
import { maybe } from '@sbizeul/fp-flow'

const just: Maybe<string> = maybe.of('foo')
```

## fromNullable :: a -> Maybe a
```javascript
import { maybe } from '@sbizeul/fp-flow'

const unsafe: ?string = null

const safe: Maybe<string> = maybe.fromNullable(unsafe)
```

## fromEither :: Either a b -> Maybe b
```javascript
import { maybe, either } from '@sbizeul/fp-flow'

const just: Maybe<string> = maybe.fromEither(either.right('foo'))

const nothing: Maybe<string> = maybe.fromEither(either.left('bar'))
```

## map :: (a -> b) -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<number> = maybe.map(x => x * 2, maybe.of(5))
```

## map2 :: (a -> b) -> Maybe a -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<number[]> = maybe.map2(x => x * 2, maybe.of(2), maybe.of(3))
```

## map3 :: (a -> b) -> Maybe a -> Maybe a -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<number[]> = maybe.map3(x => x * 2, maybe.of(2), maybe.of(3), maybe.of(4))
```

## map4 :: (a -> b) -> Maybe a -> Maybe a -> Maybe a -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<number[]> = maybe.map4(x => x * 2, maybe.of(2), maybe.of(3), maybe.of(4))
```

## chain :: (a -> Maybe b) -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<string> = maybe.chain(x => maybe.just(x.toString()), maybe.of(2))
```

## flatMap :: (a -> Maybe b) -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<string> = maybe.flatMap(x => maybe.just(x.toString()), maybe.of(2))
```

## bind :: (a -> Maybe b) -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<string> = maybe.bind(x => maybe.just(x.toString()), maybe.of(2))
```

## ap :: Maybe (a -> b) -> Maybe a -> Maybe b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: Maybe<number> = maybe.ap(maybe.just(x => x * 2), maybe.of(2))
```

## equals :: Maybe a -> Maybe a -> Bool
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: boolean = maybe.equals(maybe.of(5), maybe.of(5)) // true

const y: boolean = maybe.equals(maybe.of(5), maybe.of(10)) // false
```

## isJust :: Maybe a -> Bool
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: boolean = maybe.isJust(maybe.of(2)) // true
```

## isNothing :: Maybe a -> Bool
```javascript
import { maybe } from '@sbizeul/fp-flow'

const y: boolean = maybe.isNothing(maybe.nothing()) // true
```

## get :: Maybe a -> a
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: number = maybe.get(maybe.of(2)) // 2

maybe.get(maybe.nothing()) // Throws
```

## getOrElse :: (() -> a) -> a
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: number = maybe.getOrElse(() => 0,maybe.of(2)) // 2

const y: number = maybe.getOrElse(() => 0, maybe.nothing()) // 0
```

## fold :: (a -> b) -> (a -> b) -> b
```javascript
import { maybe } from '@sbizeul/fp-flow'

const x: number = maybe.fold(() => 0, x => x * 2, maybe.of(2)) // 4

const y: number = maybe.fold(() => 0, x => x * 2, maybe.nothing()) // 0
```