E2 tally output for [Universe](http://www.universe-control.com/index-en.html) via UDP

# Usage

See [Tally Usage](https://github.com/qmsk/e2#usage) for the general `tally` usage options, including the required E2 discovery/client options.

## UDP

Send UDP messages to `192.168.56.101:3050` using the default template:

`tally  --universe-udp-addr=192.168.56.101`

The resulting UDP packets for an E2 configured with two tally inputs (`tally=1` and `tally=2`), with the `tally=1` input active on program:

```
Internet Protocol Version 4, Src: 192.168.56.1, Dst: 192.168.56.255
User Datagram Protocol, Src Port: 54733 (54733), Dst Port: 3050 (3050)

0000  3c 74 61 6c 6c 79 31 2d 68 69 67 68 3e            <tally1-high>
0000  3c 74 61 6c 6c 79 32 2d 6c 6f 77 3e               <tally2-low>
```

## UDP + Template 
Send UDP messages using a custom format:

`tally --universe-udp-addr=192.168.56.255 --universe-tally-template cmd/tally/universe-tally.template`

The template argument should be a path to a [Template](#template) file used to generate the output UDP packet payloads.

# Template

The Universe Tally UDP sender uses a [Go template](https://golang.org/pkg/text/template/#pkg-overview) ([Hugo Tutorial](https://gohugo.io/templates/go-templates/)) to generate the UDP packets.

The root context of the template is the [tally `State`](https://gowalker.org/github.com/qmsk/e2/tally#State) struct, offering the `.Tally` map of `TallyID: TallyState`.

The [`TallyState`](https://gowalker.org/github.com/qmsk/e2/tally#TallyState) struct includes the [`Status`](https://gowalker.org/github.com/qmsk/e2/tally#Status) struct with the `Program`, `Preview` and `Active` fields.

## Example
The default template:

```
{{ range $id, $state := .Tally }}
<tally{{$id}}-{{ if $state.Status.Program }}high{{ else }}low{{ end }}>
{{ end }}
```

