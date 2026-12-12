include ../scripts/student-assignment.mk

test: test-hosted test-source-transport
.PHONY: test-hosted test-source-transport
ifeq ($(origin RUSTGM_TEST_APP),file)
test-hosted test-source-transport: all
endif
test-hosted:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa44-hosted -- $(PYTHON) "$(ROOT)/scripts/check_hosted_fixture.py" --assignment pa44 --app "$(abspath $(RUSTGM_TEST_APP))" --out "$(or $(RUSTGM_CHECK_OUT),$(ROOT)/obj/pa44-hosted/$$(date +%s%N))"
test-source-transport:
	$(PYTHON) "$(ROOT)/scripts/storage.py" run --prune-under obj/pa44-transport -- $(PYTHON) "$(ROOT)/scripts/check_pa44_source_transport.py" --app "$(abspath $(RUSTGM_TEST_APP))" --out "$(or $(RUSTGM_CHECK_OUT),$(ROOT)/obj/pa44-transport/$$(date +%s%N))"
