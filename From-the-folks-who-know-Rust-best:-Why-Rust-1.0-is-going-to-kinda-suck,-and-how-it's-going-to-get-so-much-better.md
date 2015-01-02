# HELLO INTERNET! THIS PAGE IS A WORK IN PROGRESS! PLEASE COME BACK WHEN IT'S DONE! UNTIL THEN, TAKE NOTHING AT FACE VALUE AND TRUST NOTHING WRITTEN HERE :)

There's a misconception that 1.0 means "done, just unpolished". But Rust 1.0 suffers from a lack of many features (non-lexical borrows, associated constants, anonymized return types, guaranteed tail-call elimination, SIMD, etc.) that will temporarily make things far more painful than they need to be. Instead of waiting for the bloodthirsty internet to tear us to pieces, let's tear ourselves to pieces in the most informed way possible, while reassuring people that this isn't the final state of the language and that things are going to get better).

Start by adding sections to focus the efforts. Try to keep criticisms topic-based rather than feature-based: for example, instead of having a section for "why the lack of higher-kinded types sucks", have "why collections suck" and "why error handling sucks" and talk about HKT in each as needed.

Also this isn't going to become a blog post as-is or anything, don't fret about editing or perfect wording. For now this is just to collect material in a single place.

# Why error handling is rather less than optimal at the moment

# Why collections could stand some brisk polishing to really bring out that opulent shine

## There will be no generic traits for working with collections 

The primary reasons for this are largely that there are concepts that we want to be able to express in these traits that we can't really with the current type system. If we make them now, they'll be incompatible with the ideal design later. I wouldn't hold your breath, either. Some of the things we need probably won't land for a while. 

That said, because Rust lets you define a new Trait and implement it for any type you want, you can easily make your own generic collection traits for any subset of behavior and collections you're interested in.

## There will no support for custom allocators

We're still diligently hacking away at how exactly this should work, and we can't implement an API that doesn't exist.

## There will be no support for emplacement

Still hackin'

## Fixed-length on-stack arrays suck

Fixed-length arrays, denoted `[T; n]` currently enjoy some compiler magic to include an integer in their type. Unfortunately, nothing else can use this magic. So that means you can't have `MyVecOnTheStack<T, n>`. This needs [static generic parameters](https://github.com/rust-lang/rfcs/pull/56) which has been officially postponed for 1.0, as it would be fairly complex to implement, but should be backwards-compatible.

Also, even if you wanted to hardcode `n`, you also can't allow for partially initialized arrays either, because the current rules ensure the destructor of every field of a struct to be called. In the case of a `[T; n]`, this means that every index will be destructed unconditionally. For types that don't actually *have* a destructor (like references and primitives), that's fine. For arbitrary types, that's Undefined Behaviour. This should be handled in some form by the [ManuallyDrop proposal](https://github.com/rust-lang/rfcs/pull/197), which is unlikely to be merged for 1.0.

One day we'll have the tooling, though. Then we can do some great stuff here!

## There will be no support for custom comparators

There is some experimental support for [comparators in collect-rs](http://gankro.github.io/collect-rs/collect/compare/index.html), the experimental expansion-pack for libcollections, but it probably won't be ready for 1.0.

That said, for some simple use-cases you can make a new-type wrapper to change the implementation of `Ord` for that type. 

## There will be no support for insertion/removal during iteration

The way iterators work makes this [basically impossible](http://cglab.ca/~abeinges/blah/rust-lifetimes-and-collections/). We need a different kind of iteration to support this, and it won't be ready for 1.0. [collect-rs has some experimental support in the form of Cursors](http://gankro.github.io/collect-rs/collect/proto/dlist/struct.Cursor.html).

# Why I/O, I politely submit, is somewhat dispossessed of the sophistication becoming of proper society