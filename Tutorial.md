#How to use the Datafission API.
The ubiquitous 'hello world' tutorial. It performs the following actions:
  1. constructs a context
  1. constructs a proxy context
  1. creates a record in the context
  1. adds data to the record and publishes it
  1. subscribes for the record from the proxy context

###Step 1: construct a context

        // create the context that will hold the record(s)
        Context context = new Context("HelloWorld context");

        // enable remote access to the context, this opens a TCP server socket on localhost:222222
        Publisher publisher = new Publisher(context, new StringProtocolCodec(), TcpChannelUtils.LOCALHOST_IP, 22222);


###Step 2: construct a proxy context

        // NOTE: the protocol codec must be the same type as the publisher it connects to
        final StringProtocolCodec proxyCodec = new StringProtocolCodec();

        // this factory provides the TCPChannel the proxy context uses
        final TcpChannelBuilderFactory channelBuilderFactory =
            new TcpChannelBuilderFactory(proxyCodec.getFrameEncodingFormat(), new StaticEndPointAddressFactory(
                new EndPointAddress(TcpChannelUtils.LOCALHOST_IP, 22222)));

        // create the proxy context
        IObserverContext proxyContext = new ProxyContext("HelloWorld proxy", proxyCodec, channelBuilderFactory);



###Step 3: create a record

        // create the record
        IRecord helloWorldRecord = context.getOrCreateRecord("HelloWorld record");


###Step 4: add data to the record and publish

        // add data to the record
        helloWorldRecord.put("a message", "Hello World!");
        helloWorldRecord.put("the time", new Date().toString());
        helloWorldRecord.put("pi", DoubleValue.valueOf(3.1415926535898d));

        // publish the changes
        context.publishAtomicChange(helloWorldRecord);


###Step 5: subscribe for the record from the proxy context

        // create a listener
        IRecordListener listener = new IRecordListener()
        {
            @Override
            public void onChange(IRecord imageValidInCallingThreadOnly, IRecordChange atomicChange)
            {
                // NOTE: this is the correct way to snapshot a record image in a listener
                ImmutableRecord mySnapshot = ImmutableRecord.snapshot(imageValidInCallingThreadOnly);
                System.out.println(mySnapshot);
            }
        };

        // register for record changes
        proxyContext.addObserver(listener, "HelloWorld record");


##Putting it all together
	public class HelloWorld
	{
		public static void main(String[] args) throws IOException
		{
			// create the context that will hold the record(s)
			Context context = new Context("HelloWorld context");

			// enable remote access to the context, this opens a TCP server socket on localhost:222222
			Publisher publisher = new Publisher(context, new StringProtocolCodec(), TcpChannelUtils.LOCALHOST_IP, 22222);


			// NOTE: the protocol codec must be the same type as the publisher it connects to
			final StringProtocolCodec proxyCodec = new StringProtocolCodec();

			// this factory provides the TCPChannel the proxy context uses
			final TcpChannelBuilderFactory channelBuilderFactory =
				new TcpChannelBuilderFactory(proxyCodec.getFrameEncodingFormat(), new StaticEndPointAddressFactory(
					new EndPointAddress(TcpChannelUtils.LOCALHOST_IP, 22222)));

			// create the proxy context
			IObserverContext proxyContext = new ProxyContext("HelloWorld proxy", proxyCodec, channelBuilderFactory);

			// create the record
			IRecord helloWorldRecord = context.getOrCreateRecord("HelloWorld record");

			// add data to the record
			helloWorldRecord.put("a message", "Hello World!");
			helloWorldRecord.put("the time", new Date().toString());
			helloWorldRecord.put("pi", DoubleValue.valueOf(3.1415926535898d));

			// publish the changes
			context.publishAtomicChange(helloWorldRecord);

			// create a listener
			IRecordListener listener = new IRecordListener()
			{
				@Override
				public void onChange(IRecord imageValidInCallingThreadOnly, IRecordChange atomicChange)
				{
					// NOTE: this is the correct way to snapshot a record image in a listener
					ImmutableRecord mySnapshot = ImmutableRecord.snapshot(imageValidInCallingThreadOnly);
					System.out.println(mySnapshot);
				}
			};

			// register for record changes
			proxyContext.addObserver(listener, "HelloWorld record");

			// all threads in Datafission are daemon so block here until keyboard input occurs
			System.in.read();
		}
	}



After running this, output similar to the following will appear in your console

	(Immutable)HelloWorld proxy|HelloWorld record|1|{a message=SHello World!,the time=SWed Mar 11 19:07:35 GMT 2015,pi=D3.1415926535898}|subMaps{}

## RPC
The code below builds on the previous tutorial code and shows how a context can publish an RPC and a proxy context can invoke the RPC

	public class HelloWorld_RPC
	{
		public static void main(String[] args) throws Exception
		{
			// create the context that will publish the RPC
			Context context = new Context("HelloWorld context");

			// enable remote access to the context, this opens a TCP server socket on localhost:222222
			Publisher publisher = new Publisher(context, new StringProtocolCodec(), TcpChannelUtils.LOCALHOST_IP, 22222);

			// NOTE: the protocol codec must be the same type as the publisher it connects to
			final StringProtocolCodec proxyCodec = new StringProtocolCodec();

			// this factory provides the TCPChannel the proxy context uses
			final TcpChannelBuilderFactory channelBuilderFactory =
				new TcpChannelBuilderFactory(proxyCodec.getFrameEncodingFormat(), new StaticEndPointAddressFactory(
					new EndPointAddress(TcpChannelUtils.LOCALHOST_IP, 22222)));

			// create the proxy context
			ProxyContext proxyContext = new ProxyContext("HelloWorld proxy", proxyCodec, channelBuilderFactory);

			// Construct the RPC
			IRpcInstance rpc = new RpcInstance(new IRpcExecutionHandler()
			{
				@Override
				public IValue execute(IValue... args) throws TimeOutException, ExecutionException
				{
					// this is the 'body' of the RPC,
					// in this case just returning a string that echos
					// the first received argument + "world!"
					return TextValue.valueOf(args[0].textValue() + "world!");
				}
			}, TypeEnum.TEXT, "helloWorldRpc", TypeEnum.TEXT);

			// publish the RPC
			context.createRpc(rpc);

			// Call the RPC - NOTE: we use ContextUtils that manages getting the RPC object to invoke
			IValue result = ContextUtils.getRpc(proxyContext, 1000, "helloWorldRpc").execute(TextValue.valueOf("hello"));

			System.out.println("RPC result: " + result.textValue());
		}
	}

The output from running this will show

    RPC result: helloworld!