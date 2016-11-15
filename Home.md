[dinesh@ve0518 release]$ ninja
[28/1141] cd /data/10/dinesh/rc_test/apache-kudu-1.1.0/build/release/src/kudu/util && /data/10/dinesh/rc_test/apache-kudu-1.1.0/build-suppo...n_info.py --version=1.1.0 --build-type=RELEASE /data/10/dinesh/rc_test/apache-kudu-1.1.0/build/release/src/kudu/generated/version_defines.
/data/10/dinesh/rc_test/apache-kudu-1.1.0/build-support/gen_version_info.py:27: DeprecationWarning: the sha module is deprecated; use the hashlib module instead
  import sha
fatal: Not a git repository (or any of the parent directories): .git
INFO:root:Build appears to be outside of a git repository... continuing without repository information.
[149/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util.dir/net/sockaddr.cc.o
../../src/kudu/util/net/sockaddr.cc: In member function ‘kudu::Status kudu::Sockaddr::LookupHostname(std::string*) const’:
../../src/kudu/util/net/sockaddr.cc:131:68: warning: ‘rc’ may be used uninitialized in this function [-Wmaybe-uninitialized]
     return Status::NetworkError("getnameinfo", gai_strerror(rc), rc);
                                                                    ^
[180/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util.dir/status.cc.o
../../src/kudu/util/status.cc: In member function ‘std::string kudu::Status::CodeAsString() const’:
../../src/kudu/util/status.cc:107:26: warning: ‘type’ may be used uninitialized in this function [-Wmaybe-uninitialized]
   return std::string(type);
                          ^
[228/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util.dir/net/net_util.cc.o
../../src/kudu/util/net/net_util.cc: In member function ‘kudu::Status kudu::HostPort::ResolveAddresses(std::vector<kudu::Sockaddr>*) const’:
../../src/kudu/util/net/net_util.cc:130:23: warning: ‘rc’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       gai_strerror(rc));
                       ^
[246/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util.dir/env_posix.cc.o
../../src/kudu/util/env_posix.cc: In member function ‘virtual kudu::Status kudu::{anonymous}::PosixEnv::NewTempRWFile(const kudu::RWFileOptions&, const string&, std::string*, gscoped_ptr<kudu::RWFile>*)’:
../../src/kudu/util/env_posix.cc:517:28: warning: ‘fd’ may be used uninitialized in this function [-Wmaybe-uninitialized]
         pending_sync_(false) {}
                            ^
../../src/kudu/util/env_posix.cc:793:9: note: ‘fd’ was declared here
     int fd;
         ^
../../src/kudu/util/env_posix.cc: In member function ‘virtual kudu::Status kudu::{anonymous}::PosixEnv::NewTempWritableFile(const kudu::WritableFileOptions&, const string&, std::string*, gscoped_ptr<kudu::WritableFile>*)’:
../../src/kudu/util/env_posix.cc:324:28: warning: ‘fd’ may be used uninitialized in this function [-Wmaybe-uninitialized]
         pending_sync_(false) {}
                            ^
../../src/kudu/util/env_posix.cc:767:9: note: ‘fd’ was declared here
     int fd;
         ^
[265/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util_exported.dir/net/sockaddr.cc.o
../../src/kudu/util/net/sockaddr.cc: In member function ‘kudu::Status kudu::Sockaddr::LookupHostname(std::string*) const’:
../../src/kudu/util/net/sockaddr.cc:131:68: warning: ‘rc’ may be used uninitialized in this function [-Wmaybe-uninitialized]
     return Status::NetworkError("getnameinfo", gai_strerror(rc), rc);
                                                                    ^
[281/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util_exported.dir/status.cc.o
../../src/kudu/util/status.cc: In member function ‘std::string kudu::Status::CodeAsString() const’:
../../src/kudu/util/status.cc:107:26: warning: ‘type’ may be used uninitialized in this function [-Wmaybe-uninitialized]
   return std::string(type);
                          ^
[295/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util.dir/debug/trace_event_impl.cc.o
../../src/kudu/util/debug/trace_event_impl.cc: In member function ‘std::string kudu::debug::TraceLog::EventToConsoleMessage(unsigned char, const MicrosecondsInt64&, kudu::debug::TraceEvent*)’:
../../src/kudu/util/debug/trace_event_impl.cc:1942:48: warning: ‘duration’ may be used uninitialized in this function [-Wmaybe-uninitialized]
     log << StringPrintf(" (%.3f ms)", duration / 1000.0f);
                                                ^
[310/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util_exported.dir/env_posix.cc.o
../../src/kudu/util/env_posix.cc: In member function ‘virtual kudu::Status kudu::{anonymous}::PosixEnv::NewTempRWFile(const kudu::RWFileOptions&, const string&, std::string*, gscoped_ptr<kudu::RWFile>*)’:
../../src/kudu/util/env_posix.cc:517:28: warning: ‘fd’ may be used uninitialized in this function [-Wmaybe-uninitialized]
         pending_sync_(false) {}
                            ^
../../src/kudu/util/env_posix.cc:793:9: note: ‘fd’ was declared here
     int fd;
         ^
../../src/kudu/util/env_posix.cc: In member function ‘virtual kudu::Status kudu::{anonymous}::PosixEnv::NewTempWritableFile(const kudu::WritableFileOptions&, const string&, std::string*, gscoped_ptr<kudu::WritableFile>*)’:
../../src/kudu/util/env_posix.cc:324:28: warning: ‘fd’ may be used uninitialized in this function [-Wmaybe-uninitialized]
         pending_sync_(false) {}
                            ^
../../src/kudu/util/env_posix.cc:767:9: note: ‘fd’ was declared here
     int fd;
         ^
[324/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util_exported.dir/net/net_util.cc.o
../../src/kudu/util/net/net_util.cc: In member function ‘kudu::Status kudu::HostPort::ResolveAddresses(std::vector<kudu::Sockaddr>*) const’:
../../src/kudu/util/net/net_util.cc:130:23: warning: ‘rc’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       gai_strerror(rc));
                       ^
[331/1141] Building CXX object src/kudu/util/CMakeFiles/kudu_util_exported.dir/debug/trace_event_impl.cc.o
../../src/kudu/util/debug/trace_event_impl.cc: In member function ‘std::string kudu::debug::TraceLog::EventToConsoleMessage(unsigned char, const MicrosecondsInt64&, kudu::debug::TraceEvent*)’:
../../src/kudu/util/debug/trace_event_impl.cc:1942:48: warning: ‘duration’ may be used uninitialized in this function [-Wmaybe-uninitialized]
     log << StringPrintf(" (%.3f ms)", duration / 1000.0f);
                                                ^
[419/1141] Building CXX object src/kudu/common/CMakeFiles/kudu_common_exported.dir/row_operations.cc.o
In file included from ../../src/kudu/common/row.h:30:0,
                 from ../../src/kudu/common/row_changelist.h:27,
                 from ../../src/kudu/common/row_operations.h:24,
                 from ../../src/kudu/common/row_operations.cc:18:
../../src/kudu/util/bitmap.h: In member function ‘kudu::Status kudu::RowOperationsPBDecoder::DecodeInsertOrUpsert(const uint8_t*, const kudu::ClientServerMapping&, kudu::DecodedRowOperation*)’:
../../src/kudu/util/bitmap.h:49:25: warning: ‘client_null_map’ may be used uninitialized in this function [-Wmaybe-uninitialized]
   return bitmap[idx >> 3] & (1 << (idx & 7));
                         ^
../../src/kudu/common/row_operations.cc:315:18: note: ‘client_null_map’ was declared here
   const uint8_t* client_null_map;
                  ^
In file included from ../../src/kudu/common/row.h:30:0,
                 from ../../src/kudu/common/row_changelist.h:27,
                 from ../../src/kudu/common/row_operations.h:24,
                 from ../../src/kudu/common/row_operations.cc:18:
../../src/kudu/util/bitmap.h: In member function ‘kudu::Status kudu::RowOperationsPBDecoder::DecodeUpdateOrDelete(const kudu::ClientServerMapping&, kudu::DecodedRowOperation*)’:
../../src/kudu/util/bitmap.h:49:25: warning: ‘client_null_map’ may be used uninitialized in this function [-Wmaybe-uninitialized]
   return bitmap[idx >> 3] & (1 << (idx & 7));
                         ^
../../src/kudu/common/row_operations.cc:388:18: note: ‘client_null_map’ was declared here
   const uint8_t* client_null_map;
                  ^
[510/1141] Building CXX object src/kudu/cfile/CMakeFiles/cfile.dir/bshuf_block.cc.o
../../src/kudu/cfile/bshuf_block.cc: In member function ‘kudu::Status kudu::cfile::BShufBlockDecoder<Type>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType Type = (kudu::DataType)4u]’:
../../src/kudu/cfile/bshuf_block.cc:133:12: warning: ‘mid_key’ may be used uninitialized in this function [-Wmaybe-uninitialized]
     } else if (mid_key > target) {
            ^
[658/1141] Building CXX object src/kudu/cfile/CMakeFiles/cfile.dir/type_encodings.cc.o
In file included from ../../src/kudu/cfile/type_encodings.cc:29:0:
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)5u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       if (cur_elem > target) {
       ^
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)4u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)3u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)2u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)1u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)0u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
[748/1141] Building CXX object src/kudu/server/CMakeFiles/server_process.dir/tracing-path-handlers.cc.o
../../src/kudu/server/tracing-path-handlers.cc: In function ‘kudu::Status kudu::server::{anonymous}::BeginRecording(const kudu::WebCallbackRegistry::WebRequest&, kudu::debug::TraceLog::Mode)’:
../../src/kudu/server/tracing-path-handlers.cc:121:44: warning: ‘options’ may be used uninitialized in this function [-Wmaybe-uninitialized]
     static_cast<TraceLog::Options>(options));
                                            ^
[848/1141] Building CXX object src/kudu/cfile/CMakeFiles/encoding-test.dir/encoding-test.cc.o
In file included from ../../src/kudu/cfile/encoding-test.cc:31:0:
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)5u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       if (cur_elem > target) {
       ^
../../src/kudu/cfile/rle_block.h: In member function ‘void kudu::cfile::TestEncoding::DoSeekTest(BlockBuilderType*, int, int, bool) [with BlockBuilderType = kudu::cfile::RleIntBlockBuilder<(kudu::DataType)5u>; BlockDecoderType = kudu::cfile::RleIntBlockDecoder<(kudu::DataType)5u>; kudu::DataType IntType = (kudu::DataType)5u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h:361:15: note: ‘cur_elem’ was declared here
       CppType cur_elem;
               ^
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)0u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       if (cur_elem > target) {
       ^
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)1u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)2u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)3u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘kudu::Status kudu::cfile::RleIntBlockDecoder<IntType>::SeekAtOrAfterValue(const void*, bool*) [with kudu::DataType IntType = (kudu::DataType)4u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h: In member function ‘void kudu::cfile::TestEncoding::DoSeekTest(BlockBuilderType*, int, int, bool) [with BlockBuilderType = kudu::cfile::RleIntBlockBuilder<(kudu::DataType)4u>; BlockDecoderType = kudu::cfile::RleIntBlockDecoder<(kudu::DataType)4u>; kudu::DataType IntType = (kudu::DataType)4u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
../../src/kudu/cfile/rle_block.h:361:15: note: ‘cur_elem’ was declared here
       CppType cur_elem;
               ^
../../src/kudu/cfile/rle_block.h: In member function ‘void kudu::cfile::TestEncoding::DoSeekTest(BlockBuilderType*, int, int, bool) [with BlockBuilderType = kudu::cfile::RleIntBlockBuilder<(kudu::DataType)0u>; BlockDecoderType = kudu::cfile::RleIntBlockDecoder<(kudu::DataType)0u>; kudu::DataType IntType = (kudu::DataType)0u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       if (cur_elem > target) {
       ^
../../src/kudu/cfile/rle_block.h:361:15: note: ‘cur_elem’ was declared here
       CppType cur_elem;
               ^
../../src/kudu/cfile/rle_block.h: In member function ‘void kudu::cfile::TestEncoding::DoSeekTest(BlockBuilderType*, int, int, bool) [with BlockBuilderType = kudu::cfile::RleIntBlockBuilder<(kudu::DataType)1u>; BlockDecoderType = kudu::cfile::RleIntBlockDecoder<(kudu::DataType)1u>; kudu::DataType IntType = (kudu::DataType)1u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       if (cur_elem > target) {
       ^
../../src/kudu/cfile/rle_block.h:361:15: note: ‘cur_elem’ was declared here
       CppType cur_elem;
               ^
../../src/kudu/cfile/rle_block.h: In member function ‘void kudu::cfile::TestEncoding::DoSeekTest(BlockBuilderType*, int, int, bool) [with BlockBuilderType = kudu::cfile::RleIntBlockBuilder<(kudu::DataType)2u>; BlockDecoderType = kudu::cfile::RleIntBlockDecoder<(kudu::DataType)2u>; kudu::DataType IntType = (kudu::DataType)2u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       if (cur_elem > target) {
       ^
../../src/kudu/cfile/rle_block.h:361:15: note: ‘cur_elem’ was declared here
       CppType cur_elem;
               ^
../../src/kudu/cfile/rle_block.h: In member function ‘void kudu::cfile::TestEncoding::DoSeekTest(BlockBuilderType*, int, int, bool) [with BlockBuilderType = kudu::cfile::RleIntBlockBuilder<(kudu::DataType)3u>; BlockDecoderType = kudu::cfile::RleIntBlockDecoder<(kudu::DataType)3u>; kudu::DataType IntType = (kudu::DataType)3u]’:
../../src/kudu/cfile/rle_block.h:370:7: warning: ‘cur_elem’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       if (cur_elem > target) {
       ^
../../src/kudu/cfile/rle_block.h:361:15: note: ‘cur_elem’ was declared here
       CppType cur_elem;
               ^
[888/1141] Building CXX object src/kudu/tablet/CMakeFiles/tablet.dir/tablet_bootstrap.cc.o
../../src/kudu/tablet/tablet_bootstrap.cc: In member function ‘kudu::Status kudu::tablet::TabletBootstrap::PlayWriteRequest(kudu::consensus::ReplicateMsg*, const kudu::consensus::CommitMsg&)’:
../../src/kudu/tablet/tablet_bootstrap.cc:1250:33: warning: ‘state’ may be used uninitialized in this function [-Wmaybe-uninitialized]
   if (tracking_results && state == ResultTracker::NEW) {
                                 ^
[1013/1141] Building CXX object src/kudu/consensus/CMakeFiles/log-test.dir/log-test.cc.o
../../src/kudu/consensus/log-test.cc: In member function ‘void kudu::log::LogTest::DoCorruptionTest(kudu::log::CorruptionType, kudu::log::LogTest::CorruptionPosition, const kudu::Status&, int)’:
../../src/kudu/consensus/log-test.cc:298:66: warning: ‘offset’ may be used uninitialized in this function [-Wmaybe-uninitialized]
       env_.get(), log_->ActiveSegmentPathForTests(), type, offset));
                                                                  ^
[1031/1141] Building CXX object src/kudu/tools/CMakeFiles/kudu.dir/tool_action_test.cc.o
../../src/kudu/tools/tool_action_test.cc:33:1: warning: multi-line comment [-Wcomment]
 //   kudu test loadgen \
 ^
../../src/kudu/tools/tool_action_test.cc:49:1: warning: multi-line comment [-Wcomment]
 //   kudu test loadgen \
 ^
../../src/kudu/tools/tool_action_test.cc:65:1: warning: multi-line comment [-Wcomment]
 //   kudu test loadgen \
 ^
../../src/kudu/tools/tool_action_test.cc:82:1: warning: multi-line comment [-Wcomment]
 //   kudu test loadgen \
 ^
In file included from ../../src/kudu/common/schema.h:33:0,
                 from ../../src/kudu/tools/tool_action_test.cc:107:
../../src/kudu/gutil/strings/substitute.h: In function ‘kudu::Status kudu::tools::{anonymous}::TestLoadGenerator(const kudu::tools::RunnerContext&)’:
../../src/kudu/gutil/strings/substitute.h:112:13: warning: ‘count’ may be used uninitialized in this function [-Wmaybe-uninitialized]
             - scratch_) {}
             ^
../../src/kudu/tools/tool_action_test.cc:573:14: note: ‘count’ was declared here
     uint64_t count;
              ^
[1035/1141] Building CXX object src/kudu/integration-tests/CMakeFiles/integration-tests.dir/log_verifier.cc.o
../../src/kudu/integration-tests/log_verifier.cc: In member function ‘kudu::Status kudu::LogVerifier::VerifyCommittedOpIdsMatch()’:
../../src/kudu/integration-tests/log_verifier.cc:137:16: warning: ‘*((void*)& expected_term +8)’ may be used uninitialized in this function [-Wmaybe-uninitialized]
         } else if (this_ts_term != expected_term) {
                ^
[1141/1141] Linking CXX executable bin/client-test
[dinesh@ve0518 release]$