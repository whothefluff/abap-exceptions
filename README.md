# abap-exceptions

Exceptions for ABAP that take any message, know their origin and can travel in groups.

## Why

In usual ABAP, every error gets its own exception class.
Each one has the same generated constructor, a pile of `textid` constants and attributes that only exist for `&1`.
In the end, the user still reads "An exception was raised".

Here:

- **Any message goes in.**
  `zcx_static_check` and `zcx_no_check` take every T100 message, so most errors need no class of their own.
- **RAP messages from birth.**
  A caught exception goes straight into `reported`.
- **An honest stack trace.**
  `stack_trace( )` starts at the `raise`, not somewhere inside a constructor.
- **Several errors, one exception.**
  `zcx_static_check_aggr` and `zcx_no_check_aggr` carry a whole list.
- **The root cause in one line.**
  `zcl_exception_reader` turns the chain of previous exceptions into a table.

## Examples

### An error with a cause

```abap
try.

  final(stock) = warehouse->stock_of( material ).

catch cx_root into final(cause) ##CATCH_ALL. "whatever the remote system throws

  raise exception new zcx_static_check( i_t100_message = new zcl_free_message( |No stock for { material }| )
                                        i_previous = cause ).

endtry.
```

### From the exception to the user

No conversion, no `case` on the message type.

```abap
try.

  shipment->pack( ).

catch zcx_static_check into final(e).

  reported-Shipment = value #( base reported-Shipment
                               ( %tky = shipment_key
                                 %msg = e ) ).

endtry.
```

### The whole story

From the original cause to the last exception on top:

```abap
final(reader) = new zcl_exception_reader( e ).

final(story) = concat_lines_of( table = value string_table( for <link> in reader->reversed( )->chain
                                                            ( <link>-exc->get_text( ) ) )
                                sep = ` > ` ).
```

And the place where it happened:

```abap
final(stack) = e->stack_trace( )->as_text( xco_cp_call_stack=>format->adt( ) )->get_lines( )->value.

final(origin) = stack[ 1 ].
```

## Dependencies

Pull this with [abapGit](https://abapgit.org) first:

1. [abap-message-component](https://github.com/whothefluff/abap-message-component)

The message in the first example comes from [abap-messages](https://github.com/whothefluff/abap-messages),
but any other T100 message works too.

Works in ABAP Cloud, also on steampunk (SAP BTP ABAP environment).
All public classes have a C1 release, so ABAP Cloud code in other software components can use them.
