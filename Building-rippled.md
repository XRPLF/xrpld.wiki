* As of commit 4e8c8deeaac83d18eb62c95b7425d96e11847a41 (master as of 2018-02-05) you _must_ use boost 1.65.1 or earlier.
  * Otherwise you may get compile errors that look a bit like this:
```
/boost_1_66_0/boost/asio/impl/write.hpp:263:59: error: request for member ‘empty’ in ‘((boost::asio::detail::write_op<AsyncWriteStream, ConstBufferSequence, ConstBufferIterator, CompletionCondition, WriteHandler>*)this)->boost::asio::detail::write_op<AsyncWriteStream, ConstBufferSequence, ConstBufferIterator, CompletionCondition, WriteHandler>::buffers_’, which is of non-class type ‘int’
           if ((!ec && bytes_transferred == 0) || buffers_.empty())
                                                           ^
...
scons: *** [build/gcc.release/src/ripple/unity/app_consensus.o] Error 1
scons: building terminated because of errors.
```
* As of commit 3e9e0c4b53aa29775b02f5a092c79587cebef8d0 (develop as of 2018-02-05) you _must_ use boost 1.66.

https://ripple.com/build/rippled-setup/#installing-rippled