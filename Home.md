## Predicates

### Chain(name_or_mapping = nil, &block)

Chain is the main predicate, what it does depends on what the block returns

    # main waterfall
    Wf.new
      .chain(foo: :bar) do
        # child waterfall
        Wf.new.chain(:bar){ 1 }.chain(:baz){ 2 }.chain{ 3 }
      end

##### when block doesnt return a waterfall

The child waterfall would have the following outflow: `{ bar: 1, baz: 2 }`

This illustrates that when the block returns a value which is not a waterfall, it stores the returned value of the block inside the `name_or_mapping` key of the `outflow` or doesnt store it if `name_or_mapping` is nil.

##### when block returns a waterfall

The main waterfall would have the following outflow: `{ foo: 1 }`

The main waterfall above receives the child waterfall as a return value of its `chain` block.
All waterfalls have independent outflows.

If `name_or_mapping` is `nil`, the main waterfall's `outflow` wouldnt be affected by its child (but if the child is dammed, the parent will be dammed).

If `name_or_mapping` is a `hash`, the format must be read as `{ name_in_parent_waterfall: :name_from_child_waterfall}`. In the above example, the child returned an `outflow` with `a `bar` key which has be renamed as `foo` in the main one.

It may look useless, because most of the time you may not rename, but... It makes things clear. You know exactly what you expect, you know exactly that you dont expect the rest the child may provide.
