# OCPP Integration Fix - Multiple Charger Support

## Problem Statement
When adding a second OCPP charger to the integration, the first charger's entities go unavailable and the first charger reappears as a newly discovered device. This happens due to a configuration reload cycle that disconnects all chargers.

## Root Cause Analysis
1. **Configuration Update Trigger**: `chargepoint.py` line 130-140 triggers full integration reload on any configuration change
2. **WebSocket Disconnection**: All connected chargers lose connections during reload
3. **Discovery Re-trigger**: Reconnecting chargers are treated as new devices in `api.py` `on_connect()` method

## Implementation Plan

### Phase 1: Core Configuration Update Fix

#### 1.1 Modify Configuration Update Logic (`custom_components/ocpp/chargepoint.py`)

**File**: `custom_components/ocpp/chargepoint.py`
**Lines**: 130-140 (around `post_connect()` method)

**Current Problematic Code**:
```python
# if an entry differs this will unload/reload and stop/restart the central system/websocket
self.hass.config_entries.async_update_entry(self.entry, data=updated_entry)
```

**Required Changes**:
- [ ] Add function to detect configuration change type (new charger vs existing charger modification)
- [ ] Only trigger full reload for central system settings changes
- [ ] Implement incremental charger addition without disrupting existing connections
- [ ] Add logging to track configuration update decisions

**Implementation Steps**:
1. Create helper function `should_trigger_full_reload(old_data, new_data)`
2. Compare old vs new configuration to determine change type
3. Modify `post_connect()` to use conditional update logic
4. Add fallback mechanism for edge cases

#### 1.2 Enhance Connection State Management (`custom_components/ocpp/api.py`)

**File**: `custom_components/ocpp/api.py`
**Lines**: 110-160 (around `on_connect()` method)

**Current Problematic Code**:
```python
if not config_flow:
    # discovery_info for flow
    info = {"cp_id": cp_id, "entry": self.entry}
    await self.hass.config_entries.flow.async_init(
        DOMAIN,
        context={"source": SOURCE_INTEGRATION_DISCOVERY},
        data=info,
    )
    return
```

**Required Changes**:
- [ ] Improve charger matching logic to be resilient to configuration reloads
- [ ] Add connection state preservation during configuration updates
- [ ] Implement better reconnection handling for existing chargers
- [ ] Add charger registry to track known devices across reloads

**Implementation Steps**:
1. Create charger registry/persistence mechanism
2. Modify `on_connect()` to check registry before triggering discovery
3. Add connection state tracking for each charger
4. Implement graceful reconnection logic

### Phase 2: State Preservation and Caching

#### 2.1 Implement Charger Connection Registry

**File**: `custom_components/ocpp/api.py`
**New Component**: CentralSystem class enhancement

**Required Changes**:
- [ ] Add persistent charger registry to track known chargers
- [ ] Store charger metadata (cp_id, cpid, connection state)
- [ ] Implement registry persistence across configuration reloads
- [ ] Add cleanup mechanism for disconnected chargers

**Implementation Steps**:
1. Add `self._charger_registry` to CentralSystem `__init__`
2. Create methods to manage registry (add, remove, lookup)
3. Implement registry persistence using Home Assistant storage
4. Add cleanup logic for stale entries

#### 2.2 Add Configuration Change Detection

**File**: `custom_components/ocpp/chargepoint.py`
**New Component**: Configuration comparison logic

**Required Changes**:
- [ ] Create function to compare old vs new configuration
- [ ] Detect different types of configuration changes
- [ ] Implement change categorization (new charger, existing charger update, central system update)
- [ ] Add logging for configuration change analysis

**Implementation Steps**:
1. Create `compare_configurations(old_data, new_data)` function
2. Implement change type detection logic
3. Add configuration change categorization
4. Integrate with conditional update logic

### Phase 3: Enhanced Error Handling and Recovery

#### 3.1 Add Graceful Configuration Update Handling

**File**: `custom_components/ocpp/chargepoint.py`
**Enhancement**: Error handling in `post_connect()`

**Required Changes**:
- [ ] Add try-catch blocks around configuration updates
- [ ] Implement rollback mechanism for failed updates
- [ ] Add retry logic for transient failures
- [ ] Improve error logging and user notifications

**Implementation Steps**:
1. Wrap configuration update in try-catch
2. Implement rollback for failed updates
3. Add retry mechanism with exponential backoff
4. Enhance error reporting to users

#### 3.2 Improve Connection Recovery

**File**: `custom_components/ocpp/api.py`
**Enhancement**: Connection state management

**Required Changes**:
- [ ] Add connection state tracking for each charger
- [ ] Implement automatic reconnection logic
- [ ] Add connection health monitoring
- [ ] Improve error handling for connection failures

**Implementation Steps**:
1. Add connection state tracking to charger objects
2. Implement automatic reconnection with backoff
3. Add connection health monitoring
4. Enhance error handling and recovery

### Phase 4: Testing and Validation

#### 4.1 Unit Testing

**Files**: `tests/` directory
**New Tests Required**:

**Test Cases to Add**:
- [ ] Test configuration update without full reload
- [ ] Test multiple charger addition scenarios
- [ ] Test charger reconnection after configuration reload
- [ ] Test configuration change detection logic
- [ ] Test charger registry functionality

**Implementation Steps**:
1. Create test cases for configuration update scenarios
2. Add tests for multiple charger management
3. Implement tests for connection state management
4. Add integration tests for the complete fix

#### 4.2 Integration Testing

**Test Scenarios**:
- [ ] Add second charger while first charger is connected
- [ ] Verify first charger entities remain available
- [ ] Verify first charger doesn't reappear as discovered device
- [ ] Test configuration changes for existing chargers
- [ ] Test central system configuration changes

**Implementation Steps**:
1. Set up test environment with multiple chargers
2. Test sequential charger addition
3. Verify entity availability during configuration changes
4. Test various configuration modification scenarios

### Phase 5: Documentation and Monitoring

#### 5.1 Update Documentation

**Files**: `docs/` directory
**Required Updates**:
- [ ] Update installation guide for multiple charger setup
- [ ] Add troubleshooting section for configuration issues
- [ ] Document the fix and expected behavior
- [ ] Update user guide with multiple charger best practices

#### 5.2 Add Monitoring and Logging

**Files**: `custom_components/ocpp/` directory
**Required Enhancements**:
- [ ] Add detailed logging for configuration changes
- [ ] Add metrics for connection state tracking
- [ ] Implement health check endpoints
- [ ] Add diagnostic information for troubleshooting

## Implementation Priority

### High Priority (Critical)
1. **Configuration Update Logic Fix** - Prevents the core issue
2. **Connection State Management** - Ensures stable connections
3. **Charger Registry** - Prevents rediscovery issues

### Medium Priority (Important)
4. **Error Handling and Recovery** - Improves robustness
5. **Configuration Change Detection** - Enables smart updates

### Low Priority (Nice to Have)
6. **Testing and Validation** - Ensures reliability
7. **Documentation and Monitoring** - Improves maintainability

## Risk Assessment

### High Risk
- **Breaking existing single-charger setups** - Mitigation: Thorough testing
- **Configuration corruption** - Mitigation: Rollback mechanisms

### Medium Risk
- **Performance impact** - Mitigation: Efficient implementation
- **Memory leaks** - Mitigation: Proper cleanup

### Low Risk
- **Compatibility issues** - Mitigation: Version checking
- **User confusion** - Mitigation: Clear documentation

## Success Criteria

### Functional Requirements
- [ ] Adding second charger doesn't affect first charger's entities
- [ ] First charger doesn't reappear as discovered device
- [ ] Configuration updates are targeted and non-disruptive
- [ ] Multiple chargers can be managed simultaneously

### Non-Functional Requirements
- [ ] No performance degradation
- [ ] Backward compatibility maintained
- [ ] Clear error messages and logging
- [ ] Robust error handling and recovery

## Rollout Plan

### Stage 1: Development
- Implement core fixes in development environment
- Basic functionality testing

### Stage 2: Testing
- Comprehensive testing with multiple chargers
- Edge case validation
- Performance testing

### Stage 3: Beta Release
- Release to beta users
- Collect feedback and bug reports
- Iterate on fixes

### Stage 4: Production Release
- Full release with documentation
- Monitor for issues
- Provide support

## Dependencies

### Internal Dependencies
- Home Assistant configuration system
- WebSocket connection management
- Entity registry system

### External Dependencies
- OCPP charger compatibility
- Network stability
- Home Assistant version compatibility

## Timeline Estimate

### Phase 1: 2-3 days
### Phase 2: 2-3 days
### Phase 3: 1-2 days
### Phase 4: 2-3 days
### Phase 5: 1-2 days

**Total Estimated Time: 8-13 days**

## Notes

- This fix addresses the core architectural issue in the OCPP integration
- The solution maintains backward compatibility
- Extensive testing is required due to the critical nature of the fix
- User feedback will be essential during beta testing